<template>
	<view class="main-panel">
		<view class="login">
			<text class="login-text"><text style="font-weight: bold;">H</text>ey，来跟幸运打个招呼！</text>
			<view class="login-btn">登录/注册</view>
		</view>
		<view class="entry">
			<view class="entry1">
				<view>
					<image webp src="/static/in-store_entry.png" mode="widthFix"></image>
					<text>巴拿拿拿铁</text>
				</view>
				<view class="">
					<image webp src="/static/delivery_entry.png" mode="widthFix"></image>
					<text>优质产区米糕</text>
				</view>
				<view class="">
					<image webp src="/static/enjoy_entry.png" mode="widthFix"></image>
					<text>面包超人新联名</text>
				</view>
			</view>
			<view class="entry2">
				<view>
					<image webp src="/static/coffee-coupon.png" mode="widthFix"></image>
				</view>
				<view>
					<image webp src="/static/gift-center.png" mode="widthFix"></image>
				</view>
				<view>
					<image webp src="/static/coffee-coupon.png" mode="widthFix"></image>
				</view>
				<view>
					<image webp src="/static/coffee-coupon.png" mode="widthFix"></image>
				</view>
			</view>
		</view>
		<!-- <Recommend></Recommend> -->
	</view>
</template>

<script setup>
	import Recommend from "./Recommend.vue";
</script>

<style lang="scss">
	.main-panel {
		overflow: hidden;
		border-radius: 12px;
		// position: absolute;
		position: relative;
		z-index: 1000;
		width: calc(100% - 30px);
		margin: 0 15px;
		margin-top: -38px;
		.login {
			background: linear-gradient(135deg, #1c1e22 0%, #2a2e35 100%);
			display: flex;
			font-size: 10px;
			color: #cea45f;
			height: 38px;
			justify-content: space-between;
			align-items: center;
			box-sizing: border-box;
			padding: 0 25px;
			.login-btn {
				height: 24px;
				line-height: 24px;
				border-radius: 24px;
				background-color: #ecd1a4;
				color: #292d34;
				padding: 0 15px;
			}
		}
		.entry {
			background-color: #fff;
			.entry1 {
				display: grid;
				grid-template-columns: repeat(3, 1fr);
				view {
					position: relative;
					text-align: center;
					image {
						width: 100%;
					}
					text {
						color: #999;
						font-size: 10px;
						position: absolute;
						left: 0;
						right: 0;
						bottom: 10px;
					}
				}
			}
			.entry2 {
				display: grid;
				grid-template-columns: repeat(4, 1fr);
				view {
					position: relative;
					image {
						width: 100%;
					}
				}
			}
		}
	}
</style>
