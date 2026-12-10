<template>
	<view class="swiper-container">
		<swiper class="index-swiper" circular autoplay
			@change="handleChange">
			<swiper-item v-for="(item, idx) in swipers">
				<image mode="widthFix" :src="item"></image>
			</swiper-item>
		</swiper>
		<view class="dot">
			<view v-for="(item, index) in swipers"
				:class="{
					'dot-item': true,
					'current': currentIndex === index
				}"></view>
		</view>
	</view>
</template>

<script setup>
	import { ref } from 'vue';

	const swipers = [
		"/static/swiper/swiper4.jpg",
		"/static/swiper/swiper1.png",
		"/static/swiper/swiper2.png",
		"/static/swiper/swiper3.png",
	]
	const currentIndex = ref(0);

	const handleChange = (e) => {
		const { current } = e.detail;
		currentIndex.value = current;
	}
</script>

<style lang="scss">
	wx-swiper {
		height: auto;
	}
	.swiper-container {
		position: relative;
		.index-swiper {
			width: 100%;
			height: auto;
			aspect-ratio: 1125 / 900;
			swiper-item {
				image {
					width: 100%;
					display: block;
				}
			}
		}
		.dot {
			position: absolute;
			bottom: 55px;
			width: 100%;
			display: flex;
			justify-content: center;
			.dot-item {
				width: 5px;
				height: 5px;
				border-radius: 10px;
				background-color: #c1c1c1;
			}
			.dot-item + .dot-item {
				margin-left: 10px;
			}
			.current {
				width: 15px;
				background-color: #fff;
			}
		}
	}
</style>
