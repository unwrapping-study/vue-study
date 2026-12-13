<template>
  <div>
    <h3>文本插值演示</h3>
    <p>{{ msg }}</p>
    <p>{{ num + 1 }}</p>
    <p>{{ flag ? "是" : "否" }}</p>
    <p>{{ msg.split('').reverse().join('') }}</p>
    <!-- <p>{{ var a = 1}}</p> -->
    <!-- <p>{{ if(flag) {} }}</p> -->
    <p>{{ rawHtml }}</p>
    <p v-html="rawHtml"></p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      msg: "你好，Vue3",
      num: 5,
      flag: false,
      rawHtml: "<a href='https://www.baidu.com'>百度</a>"
    }
  }
}
</script>