<script setup>
const { day, active } = defineProps({
  day: Object,
  active: Boolean,
});

const { condition, mintemp_c, maxtemp_c } = day.day;
</script>

<template>
  <div class="daycard" :class="{ active }">
    <div class="daycard__date">
      {{ new Date(day.date).toLocaleDateString("ru-RU") }}
    </div>
    <div class="daycard__condition">
      <div class="daycard__condition_text">{{ condition.text }}</div>
      <div class="daycard__condition_icon">
        <img :src="condition.icon" alt="" />
      </div>
    </div>
    <div class="daycard__temp">{{ mintemp_c }}°С - {{ maxtemp_c }}°С</div>
  </div>
</template>

<style scoped>
.daycard {
  background-color: rgba(255, 255, 255, 0.4);
  padding: 7px;
  border-radius: 12px;
  border: 1px solid transparent;
  cursor: pointer;
}
.daycard.active {
  background-color: rgba(255, 255, 255, 0.1);
  border: 1px solid #fff;
}
</style>
