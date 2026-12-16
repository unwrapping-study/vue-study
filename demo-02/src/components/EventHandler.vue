<template>
  <div>
    <h3>内联事件处理器演示</h3>
    <button v-on:click="count++">Add</button>
    <p>{{ count }}</p>
    <h3>方法事件处理器演示</h3>
    <button @click="addCount">Add</button>
    <p>{{ count }}</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      count: 0,
    };
  },
  methods: {
    addCount() {
        ++this.count;
    },
  },
};
</script>
