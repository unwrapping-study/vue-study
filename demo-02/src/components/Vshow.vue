<template>
    <div>
        <h3>v-show演示</h3>
        <p v-show="isShow">显示</p>
    </div>
</template>

<script>

export default {
    data() {
        return {
            isShow: false
        }
    },
}
</script>
