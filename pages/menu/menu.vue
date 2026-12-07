<template>
	<view class="menu-page">
		<map class="map"
		:latitude="lat"
		:longitude="lng"
		:markers="markers"></map>
		<view class="title">菜单</view>

		<!-- 建议：让用户主动点击触发定位 -->
		<button type="primary" @click="getLocation">查找附近门店</button>
		<Tabbar></Tabbar>
	</view>
</template>

<script setup>
	import { reactive, ref } from "vue";
	import Tabbar from "@/components/tabbar/index.vue";
	import { onLoad } from '@dcloudio/uni-app';

	const lat = ref();
	const lng = ref();
	const markers = reactive([]);

	// 将定位逻辑封装成函数
	const getLocation = () => {
		uni.getLocation({
			type: "gcj02",
			success(res) {
				console.log("success", res);
				// 获取成功，去调后端接口匹配门店
				const { latitude, longitude } = res
				lat.value = latitude;
				lng.value = longitude;
				markers.push({
					id: 0,
					name: "",
					latitude,
					longitude,
					width: 30,
					height: 40,
					iconPath: "../../static/marker.png"
				})
			},
			fail(err) {
				console.log("fail", err);
				// 兼容性处理：微信小程序拒绝授权的错误信息通常是 'auth deny' 或 'auth denied'
				if (err.errMsg && (err.errMsg.includes('auth deny') || err.errMsg.includes('auth denied'))) {
					uni.showModal({
						title: "提示",
						content: "需要您的位置来匹配门店，请前往设置开启",
						confirmText: "去设置",
						success(res) {
							if (res.confirm) {
								// 引导用户打开设置页
								uni.openSetting({
									success(settingRes) {
										// 如果用户在设置页开启了定位，可以在这里重新调用 getLocation
										if (settingRes.authSetting['scope.userLocation']) {
											getLocation();
										}
									}
								});
							}
						}
					})
				} else {
					// 其他错误处理（比如手机没开 GPS）
					uni.showToast({ title: '获取位置失败', icon: 'none' });
				}
			}
		})
	}

	// 如果你坚持一进页面就获取，取消下面这行的注释
	// onLoad(() => {
	// 	getLocation();
	// })
</script>
<style lang="scss">
	.map {
		width: 100%;
		height: 720rpx;
	}
</style>
