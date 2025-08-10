<script setup>
const data = defineModel({ type: String, required: true });
</script>
<template>
  <input type="text" v-focus v-model="data" />
</template>
<style scoped>
input {
  border: 1px solid #1a1a1a;
  border-radius: 8px;
  padding: 0.6rem 1.2rem;
}
</style>
