<script setup>
const { name, value } = defineProps({
  name: String,
  value: String,
});
</script>

<template>
  <div class="stat">
    <div class="stat-item">
      <div class="stat-name">{{ name }}</div>
      <div class="stat-value">{{ value }}</div>
    </div>
  </div>
</template>

<style scoped>
.stat {
  margin-bottom: 16px;
}
.stat-item {
  display: flex;
  gap: 16px;
  justify-content: space-between;
}
</style>
