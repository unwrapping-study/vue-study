<template>
  <div>
    <h3>v-for演示</h3>
    <ul>
      <li v-for="(item, index) in list" :key="index">
        {{ item }} - {{ index }}
      </li>
    </ul>
    <ul>
      <li v-for="(value, key) in person" :key="key">{{ key }}: {{ value }}</li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      list: ["Item 1", "Item 2", "Item 3"],
      person: {
        name: "John Doe",
        age: 30
      }
    };
  },
  
};
</script>
