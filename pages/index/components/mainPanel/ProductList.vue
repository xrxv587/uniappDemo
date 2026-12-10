<template>
	<view class="list-container">
		<Affix>
			<view class="filter" style="background-color: red;">filter</view>
		</Affix>
	</view>
</template>

<script setup>
	import { onLoad } from "@dcloudio/uni-app";

	import Affix from "@/components/affix/index.vue";

</script>

<style lang="scss">
	.list-container {
		margin-bottom: 20px;
		height: 1500px;
		background-color: yellow;
	}
</style>
