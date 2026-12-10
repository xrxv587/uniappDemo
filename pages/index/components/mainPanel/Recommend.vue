<template>
	<view class="recommend">
		<view class="left">
			<image webp src="/static/cash-packet.png" mode="widthFix"></image>
		</view>
		<view class="right">
			<image webp src="/static/wechat-coupon.png" mode="widthFix"></image>
			<image webp src="/static/free-gift.png" mode="widthFix"></image>
		</view>
	</view>
</template>

<script>
</script>

<style lang="scss">
	.recommend {
		margin-top: 15px;
		display: grid;
		grid-template-columns: 1fr 1fr;
		column-gap: 10px;
		.left, .right {
			image {
				display: block;
				width: 100%;
			}
		}
		.left {
			position: relative;
		}
		.right {
			display: grid;
			grid-template-rows: 1fr 1fr;
			row-gap: 10px;
		}
	}
</style>
