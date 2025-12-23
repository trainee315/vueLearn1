<template>
  <div>
    <p>{{ count }}</p>
    <button @click="onClick">增加计数</button>
  </div>
</template>

<script>
import { ref } from 'vue'
export default {
  setup() {
    let count = ref(0)

    return {
      count,
      onClick: () => {
        count.value++
      },
    }
  },
}
</script>

<style scoped>
div {
  background-color: #f0f0f0; /* 背景色：浅灰色 */
  border-radius: 12px; /* 圆角：12像素 */
  padding: 32px 24px; /* 内边距：上下32px，左右24px */
  display: flex; /* 使用Flexbox布局 */
  flex-direction: column; /* 子元素竖直排列 */
  align-items: center; /* 水平居中 */
  justify-content: center; /* 竖直居中 */
  width: fit-content; /* 宽度自适应内容 */
  margin: 0 auto; /* 外边距：上下0，左右auto（整体水平居中）*/
}

p {
  font-size: 24px; /* 字体大小：24像素 */
  font-weight: bold; /* 字体加粗 */
  color: #333; /* 字体颜色：深灰色 */
  margin-bottom: 16px; /* 下边距：16像素 */
  text-align: center; /* 文本水平居中 */
}

button {
  padding: 8px 16px; /* 内边距：上下8px，左右16px */
  font-size: 16px; /* 字体大小：16像素 */
  color: #fff; /* 字体颜色：白色 */
  background-color: #42b983; /* 背景色：绿色 */
  border: none; /* 移除边框 */
  border-radius: 4px; /* 圆角：4像素 */
  cursor: pointer; /* 鼠标样式：指针 */
  transition: background-color 0.3s; /* 过渡效果：背景色0.3秒 */
}

button:hover {
  background-color: #369970; /* 悬停时背景色：深绿色 */
}

button:active {
  transform: scale(0.98); /* 点击时缩放：98% */
}
</style>
