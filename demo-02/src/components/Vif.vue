<template>
    <div>
        <h3>v-if演示</h3>
        <p v-if="isShow">显示</p>
        <p v-else>隐藏</p>
        <button @click="isShow = !isShow">切换</button>
        <h3>v-else-if演示</h3>
        <p v-if="num > 10">大于10</p>
        <p v-else-if="num === 10">等于10</p>
        <p v-else>小于10</p>
    </div>
</template>

<script>

export default {
    data() {
        return {
            isShow: true,
            num: 10
        }
    },
}
</script>
