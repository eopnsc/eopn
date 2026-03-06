<template>
    <page-meta :page-style="themeColor"></page-meta>

    <view :class="isIphoneX ? 'iphone-x' : ''">
        <!-- 空桶租用列表滚动组件 -->
        <mescroll-uni ref="mescroll" top="20" @getData="getBucketRentList">
            <block slot="list">
                <!-- 空桶列表 -->
                <view class="bucket-list" v-if="list.length>0">
                    <view class="bucket-item" v-for="(item, index) in list" :key="index" @click="toRentDetail(item)">
                        <!-- 左侧商品信息 -->
                        <view class="item-left">
                            <view class="item-flex">
                                <view class="item-img">
                                    <image v-if="item.image" :src="$util.img(item.image)" mode="aspectFit" @error="handleImageError(index)"/>
                                    <image v-else :src="$util.img('public/uniapp/empty_bucket/default_bucket.png')" mode="aspectFit"/>
                                </view>
                                <view class="item-info">
                                    <view class="bucket-name">{{item.name}}</view>
                                    <view class="bucket-price">购买价：￥{{ formatPrice(item.buy_price) }}</view>
                                </view>
                            </view>
                        </view>
                        <!-- 右侧押金和操作按钮 -->
                        <view class="item-right">
                            <view class="deposit-price">
                                <text>押金:</text>
                                ￥{{ formatPrice(item.price) }}
                            </view>
                            <view class="rent-btn" @click.stop="toRentDetail(item)">立即租</view>
                        </view>
                    </view>
                </view>
                <!-- 空数据提示 -->
                <view v-else><ns-empty :isIndex="false" text="暂无空桶可租用"></ns-empty></view>
            </block>
        </mescroll-uni>

        <!-- 公共组件 -->
        <ns-login ref="login"></ns-login>
        <hover-nav></hover-nav>
        <loading-cover ref="loadingCover"></loading-cover>

        <!-- #ifdef MP-WEIXIN -->
        <privacy-popup ref="privacyPopup"></privacy-popup>
        <!-- #endif -->
    </view>
</template>

<script>
export default {
    name: 'EmptyBucketRentList',
    data() {
        return {
            type: '',
            types: '',
            state: 1,
            sort: 1,
            list: [], // 空桶列表
            isIphoneX: false, 
            showEmpty: false,
            mpShareData: null,
            addonIsExist: { emptyBucket: true } // 空桶租用功能开关
        };
    },
    onLoad(data) {
        // 支付宝小程序参数兼容
        // #ifdef MP-ALIPAY
        let options = my.getLaunchOptionsSync();
        options.query && Object.assign(data, options.query);
        // #endif

        this.isIphoneX = this.$util.uniappIsIPhoneX();
        
        // 小程序分享/扫码参数处理
        this.handleLaunchParams(data);
    },
    onShow() {
        // 功能开关校验（修改为空桶租用）
        setTimeout(() => {
            if (!this.addonIsExist.emptyBucket) {
                this.$util.showToast({
                    title: '商家未开启空桶租用服务',
                    mask: true,
                    duration: 2000
                });
                setTimeout(() => {
                    this.$util.redirectTo('/pages/index/index');
                }, 2000);
            }
        }, 1000);

        // 分享关系记录
        if (this.storeToken && uni.getStorageSync('source_member')) {
            this.$util.onSourceMember(uni.getStorageSync('source_member'));
        }

        // 微信小程序分享配置
        // #ifdef MP-WEIXIN
        this.$util.getMpShare().then((res) => { this.mpShareData = res; });
        // #endif
    },
    methods: {
        /**
         * 处理启动参数（分享/扫码）
         * @param {Object} data - 启动参数
         */
        handleLaunchParams(data) {
            // 分享参数接收
            if (data.source_member) {
                uni.setStorageSync('source_member', data.source_member);
            }
            // 扫码参数解析
            if (data.scene) {
                try {
                    const sceneParams = decodeURIComponent(data.scene).split('&');
                    sceneParams.forEach(item => {
                        const [key, value] = item.split('-');
                        if (key === 'sku_id') this.skuId = value;
                        if (key === 'm') uni.setStorageSync('source_member', value);
                        if (key === 'is_test') uni.setStorageSync('is_test', 1);
                    });
                } catch (e) {
                    console.error('解析扫码参数失败:', e);
                }
            }
        },

        /**
         * 获取空桶租用列表数据
         * @param {Object} mescroll - 滚动组件实例
         */
        getBucketRentList(mescroll) {
            this.showEmpty = false;
            this.$api.sendRequest({
                url: '/emptyBucket/api/emptyBucket/rentList', // 修改为对应接口
                data: {
                    page: mescroll.num,
                    page_size: mescroll.size,
                },
                success: res => {
                    this.showEmpty = true;
                    let newArr = [];
                    
                    // 接口数据处理
                    if (res.code === 0 && res.data) {
                        newArr = res.data.list;
                    } else {
                        this.$util.showToast({ title: res.message || '获取数据失败' });
                    }

                    // 测试数据（空桶租用场景）
                    newArr = [
                        {
                            name: '娃哈哈空桶（仔细阅读规则说明）',
                            buy_price: 50.00, // 购买价
                            price: 12.00,    // 押金
                            image: 'https://new.longqyb.cn/upload/1/common/images/20241029/20241029021822173018270281170_MID.png',
                            bucket_id: 1001, // 空桶ID（替换原coupon_id）
                            stock: 99,       // 库存（新增实用字段）
                            rent_rule: '租用周期7天，超期按1元/天计费' // 租用规则
                        },
                        {
                            name: '农夫山泉空桶（加厚款）',
                            buy_price: 60.00,
                            price: 15.00,
                            image: 'https://new.longqyb.cn/upload/1/common/images/20241029/20241029021822173018270281170_MID.png', // 测试默认图
                            bucket_id: 1002,
                            stock: 50,
                            rent_rule: '租用周期15天，支持免费更换'
                        },
                        {
                            name: '怡宝空桶（食品级材质）',
                            buy_price: 45.00,
                            price: 10.00,
                            image: 'https://new.longqyb.cn/upload/1/common/images/20241029/20241029021822173018270281170_MID.png',
                            bucket_id: 1003,
                            stock: 120,
                            rent_rule: '租用周期30天，可续租'
                        }
                    ];

                    // 结束下拉刷新/上拉加载
                    mescroll.endSuccess(newArr.length);
                    
                    // 列表数据拼接
                    if (mescroll.num === 1) this.list = [];
                    this.list = this.list.concat(newArr);
                    
                    // 隐藏加载遮罩
                    this.$refs.loadingCover?.hide();
                },
                fail: () => {
                    mescroll.endErr();
                    this.$refs.loadingCover?.hide();
                }
            });
        },

        /**
         * 图片加载失败处理
         * @param {Number} index - 列表索引
         */
        handleImageError(index) {
            if (this.list[index]) {
                this.list[index].image = this.$util.getDefaultImage().goods;
                this.$forceUpdate();
            }
        },

        /**
         * 跳转到租用详情页
         * @param {Object} item - 空桶数据项
         */
        toRentDetail(item) {
            this.$util.redirectTo('/deliveryPage/emptyBucket/rentDetail', {
                bucket_id: item.bucket_id // 传递空桶ID
            });
        },

        /**
         * 价格格式化（优化显示）
         * @param {Number} price - 价格
         * @returns {String} 格式化后的价格
         */
        formatPrice(price) {
            const num = parseFloat(price);
            return num.toFixed(2).split(".")[0];
        }
    },
    // 分享配置
    onShareAppMessage() {
        return this.mpShareData?.appMessage || { title: '空桶租用服务', path: '/pages/emptyBucket/rentList' };
    },
    onShareTimeline() {
        return this.mpShareData?.timeLine || { title: '便捷的空桶租用服务' };
    }
};
</script>

<style lang="scss" scoped>
// 基础变量定义（统一管理样式）
$padding: 20rpx;
$font-size-base: 28rpx;
$font-size-tag: 24rpx;
$color-line: #eee;
$color-sub: #666;
$price-color: #e64340;
$border-radius: 8rpx;

// 空列表样式
.cart-empty {
    margin-top: 104px !important;
}

// 空桶列表容器
.bucket-list {
    margin: 0 $padding * 1.5;

    // 空桶项样式
    .bucket-item {
        display: flex;
        flex-direction: column;
        background-color: #FFF;
        border-radius: 20rpx;
        margin-top: $padding;
        overflow: hidden;
        padding: $padding;
        box-shadow: 0 2rpx 10rpx rgba(0, 0, 0, 0.05); // 增加轻微阴影提升质感

        // 左侧内容
        .item-left {
            margin-bottom: $padding * 1.5;

            .item-flex {
                display: flex;
                align-items: center;
            }

            // 商品图片
            .item-img {
                width: 160rpx;
                height: 160rpx;
                border-radius: 10rpx;
                overflow: hidden;

                image {
                    width: 100%;
                    height: 100%;
                    border-radius: 10rpx;
                }
            }

            // 商品信息
            .item-info {
                margin-left: $padding;
                flex: 1;

                // 空桶名称
                .bucket-name {
                    font-weight: 600;
                    font-size: $font-size-base + 2rpx;
                    width: 460rpx;
                    word-break: break-word;
                    overflow: hidden;
                    text-overflow: ellipsis;
                    display: -webkit-box;
                    -webkit-line-clamp: 2;
                    -webkit-box-orient: vertical;
                    margin-bottom: 10rpx;
                }

                // 购买价格
                .bucket-price {
                    font-size: $font-size-tag;
                    color: $color-sub;
                }
            }
        }

        // 右侧押金和按钮
        .item-right {
            padding-top: $padding;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-top: 1px solid $color-line;

            // 押金价格
            .deposit-price {
                font-weight: bold;
                font-size: 36rpx;
                color: $price-color;

                text {
                    font-size: $font-size-base;
                    margin-right: 10rpx;
                    font-weight: bold;
                }
            }

            // 租用按钮
            .rent-btn {
                height: 50rpx;
                border-radius: $border-radius;
                line-height: 50rpx;
                padding: 0 30rpx; // 调整内边距适配按钮文字
                text-align: center;
                background: linear-gradient(90deg, #ff6700 0%, #ff8800 100%); // 调整配色更贴合租赁场景
                color: #fff;
                font-size: $font-size-tag;
                font-weight: 500;
                transition: all 0.2s;

                &:active {
                    opacity: 0.8; // 点击反馈
                }

                &.disabled {
                    background: $color-line !important;
                    color: $color-sub !important;
                }
            }
        }
    }
}
</style>