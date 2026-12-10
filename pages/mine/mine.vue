<template>
  <view class="page-container">
    <!-- 1. 顶部红色区域（高度你可以根据实际业务调整） -->
    <view class="red-box">
      我的
    </view>

    <!-- 2. 占位幽灵元素：吸附时用来撑开高度，防止下方列表往上跳 -->
    <!-- 注意：只有当 isFixed 为 true 时才显示 -->
    <!-- <view v-if="isFixed" :style="{ height: filterHeight + 'px' }"></view> -->

    <!-- 3. 需要吸顶的 filter 区域 -->
    <!-- 把 id 加在这个父容器上，这样红黄会一起吸顶 -->
    <view
      class="filter-bar"
      :class="{ 'is-fixed': isFixed }"
      id="my-filter"
	  :style="{top: menuRect.bottom + 'px'}"
    >
      <!-- 如果你只想要黄色部分吸顶，可以调整结构 -->
      <view class="yellow-box">
        filter
      </view>
    </view>

    <!-- 4. 列表内容 -->
    <view class="list-content">
      <view v-for="i in 30" :key="i" class="list-item">
        列表项 {{ i }}
      </view>
    </view>

    <!-- 5. 底部 Tabbar (假设你项目里有这个组件) -->
    <Tabbar />
  </view>
</template>

<script setup>
import { ref, getCurrentInstance, onUnmounted } from 'vue'
import { onReady, onPageScroll } from '@dcloudio/uni-app'
import Tabbar from '@/components/tabbar/index.vue'

// --- 状态定义 ---
const isFixed = ref(false)       // 是否处于吸顶状态
const filterHeight = ref(0)      // 记录 filter 区域的高度
const triggerTop = ref(0)        // 记录 filter 距离页面顶部的初始距离

const menuRect = uni.getMenuButtonBoundingClientRect();

// --- 生命周期 ---
onReady(() => {
  const proxy = getCurrentInstance()?.proxy
  if (!proxy) return

  // 页面加载时，查询 filter 元素的初始信息
  uni.createSelectorQuery()
    .in(proxy)
    .select('#my-filter')
    .boundingClientRect((rect) => {
      if (rect) {
        filterHeight.value = rect.height
        // rect.top 就是初始状态下 filter 距离屏幕顶部的距离（也就是红色块的高度）
        triggerTop.value = rect.top
        console.log('初始高度:', filterHeight.value, '触发阈值:', triggerTop.value)
      }
    })
    .exec()
})

// --- 核心：监听页面滚动 ---
onPageScroll((e) => {
  const scrollTop = e.scrollTop

  // 当滚动的距离 大于等于 filter 原本距离顶部的距离时，说明该吸顶了
  if (scrollTop >= triggerTop.value - menuRect.bottom) {
    if (!isFixed.value) {
      isFixed.value = true
      triggerOnChange(true)
	  uni.setNavigationBarColor({
	  	backgroundColor: "#fff"
	  })
    }
  } else {
    // 如果滚动距离小于初始距离，说明回滚了，取消吸顶
    if (isFixed.value) {
      isFixed.value = false
      triggerOnChange(false)
    }
  }
})

// --- 触发 onChange 逻辑 ---
function triggerOnChange(status) {
  if (status) {
    console.log('✅ 触发 onChange: filter 已成功吸顶')
    // 这里写你的业务逻辑，比如：变成白色背景、增加阴影等
  } else {
    console.log('❌ 触发 onChange: filter 取消吸顶')
  }
}
</script>

<style lang="scss" scoped>
.page-container {
  min-height: 100vh;
  background-color: #f5f5f5;
  /* 防止页面高度不够时不出现滚动条，让测试更顺畅 */
  padding-bottom: 100px;
}

/* 红色区域 */
.red-box {
  height: 400rpx; /* 对应你截图里的红色大色块高度 */
  background-color: red;
  color: #fff;
  padding: 20rpx;
}

/* 吸顶的包装层 */
.filter-bar {
  width: 100%;
  z-index: 999;
  background-color: #fff;
  transition: box-shadow 0.2s ease;

  /* 重点：吸顶时的样式 */
  &.is-fixed {
    position: fixed;
    // top: 0;
    left: 0;
    /* 注意：如果你的小程序有原生导航栏，可能需要加 top: var(--status-bar-height); */
    /* 如果没有原生导航栏，直接 top: 0 即可 */
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1); /* 吸顶后加个阴影好看些 */
  }
}

/* 黄色区域 */
.yellow-box {
  height: 90rpx;
  line-height: 90rpx;
  padding-left: 30rpx;
  background-color: yellow;
  font-size: 32rpx;
}

/* 列表区域 */
.list-content {
  background-color: #fff;

  .list-item {
    height: 100rpx;
    line-height: 100rpx;
    padding-left: 30rpx;
    border-bottom: 1px solid #eee;
    color: #333;
  }
}
</style>
