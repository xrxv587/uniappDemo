<template>
	<view>
		<Swiper></Swiper>
		<MainPanel></MainPanel>
		<Tabbar></Tabbar>
		<ProductList></ProductList>
	</view>
</template>

<script setup>
	import Tabbar from "@/components/tabbar/index.vue";
	import Swiper from "./components/swiper/index.vue";
	import MainPanel from "./components/mainPanel/index.vue";
	import ProductList from "./components/mainPanel/ProductList.vue";

	import { onPageScroll } from "@dcloudio/uni-app";

	// onPageScroll(() => {
	// 	console.log(123)
	// })

</script>

<style>

</style>
