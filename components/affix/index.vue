<template>
	<view class="affix">
		<slot>affix</slot>
	</view>
</template>

<script setup>
	import { onPageScroll, onReady } from "@dcloudio/uni-app";
	import { getCurrentInstance, ref } from "vue";

	const menuRect = uni.getMenuButtonBoundingClientRect();
	const query = uni.createSelectorQuery().in(getCurrentInstance().proxy);

	const affixTop = ref();

	onReady(() => {
		query.select(".affix").boundingClientRect(res => {
			console.log("初始位置", res.top)
			affixTop.value = res.top;
		}).exec();
	})

	onPageScroll((e) => {
		if (e.scrollTop >= affixTop.value - menuRect.bottom) {
			console.log("吸住")
		}
	})

</script>

<style lang="scss" scoped>
	// .affix {
	// 	position: sticky;
	// }
</style>
