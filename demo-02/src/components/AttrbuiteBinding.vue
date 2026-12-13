<template>
  <div>
    <h3>属性绑定演示</h3>
    <div :id="dynamicId" v-bind:class="dynamicClass">xxx</div>
    <button :disabled="isButtonDisabled">按钮</button>
    <div v-bind="objectOfAttrs">绑定多个属性</div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      dynamicId: "appid",
      dynamicClass: undefined,
      isButtonDisabled: true,
      objectOfAttrs: {
        id: 'container',
        class: 'wrapper'
      }
    };
  },
};
</script>

<style>
#appid {
  color: red;
  font-size: 20px;
}
</style>