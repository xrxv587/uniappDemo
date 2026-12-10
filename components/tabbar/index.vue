<template>?
	<view class="tabbar-container">
		<view v-for="(item, index) in tabbar" @click="handleSwitch(index)"
			:class="{'tabbar-item': true, 'active': current === index}">
			<image webp mode="widthFix" class="tabbar-icon" :src="current === index ? item.icon_a : item.icon"></image>
			<view class="tabbar-text">{{item.text}}</view>
		</view>
	</view>
</template>

<script setup>
	import { computed, reactive, ref } from "vue";

	const tabbar = reactive([
		{
			text: "首页",
			icon: "/static/tab_pics/index.png",
			icon_a: "/static/tab_pics/index_a.png",
			url: "pages/index/index",
		},
		{
			text: "菜单",
			icon: "/static/tab_pics/menu.png",
			icon_a: "/static/tab_pics/menu_a.png",
			url: "pages/menu/menu",
		},
		{
			text: "即享",
			icon: "/static/tab_pics/enjoy.png",
			icon_a: "/static/tab_pics/enjoy_a.png",
			url: "pages/index/index",
		},
		{
			text: "vip",
			icon: "/static/tab_pics/vip.png",
			icon_a: "/static/tab_pics/vip_a.png",
			url: "pages/index/index",
		},
		{
			text: "我的",
			icon: "/static/tab_pics/mine.png",
			icon_a: "/static/tab_pics/mine_a.png",
			url: "pages/mine/mine",
		},
	]);
	const current = computed(() => {
		const pages = getCurrentPages();
		const current = pages[pages.length - 1].route;
		const index = tabbar.findIndex(item => item.url === current);
		return index === -1 ? 0 : index;
	});


	const handleSwitch = (idx) => {
		uni.switchTab({
			url: `/${tabbar[idx].url}`,
		});
	}
</script>

<style lang="scss">
	.tabbar-container {
		border: 1px solid #fff;
		position: fixed;
		bottom: 25px;
		left: 15px;
		box-sizing: border-box;
		padding: 8rpx;
		width: calc(100% - 30px);
		height: 120rpx;
		border-radius: 100px;
		display: flex;
		justify-content: space-around;
		backdrop-filter: blur(2px);
		background-color: rgba(255, 255, 255, 0.6);
		// background-color: red;
		.tabbar-item {
			border-radius: 60rpx;
			flex: 1;
			padding: 18rpx;
			text-align: center;
			overflow: hidden;
			.tabbar-icon {
				width: 46rpx;
			}
			.tabbar-text {
				font-size: 20rpx;
				text-align: center;
				margin-top: -10rpx;
			}
		}
		.active {
			background-color: #fff;
			.tabbar-text {
				color: $theme-font-color;
			}
		}
	}
</style>
