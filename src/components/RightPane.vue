<script setup>
import { computed, inject } from "vue";
import Stat from "./Stat.vue";
import DayCard from "./DayCard.vue";
import { dayIndexProvide } from "../constants";
import CitySelect from "./CitySelect.vue";

const { days, current, error } = defineProps({
  days: Array,
  current: Object,
  error: String,
});
const modifiedData = computed(() => {
  return [
    {
      name: "Влажность",
      value: `${current.day.avghumidity} %`,
    },
  ];
});

const dayIndex = inject(dayIndexProvide);
</script>
<template>
  <div class="weather__additional">
    <div v-if="error">{{ error }}</div>

    <Stat :key="index" v-for="(d, index) in modifiedData" v-bind="d"></Stat>

    <div class="daycards">
      <DayCard
        :day="day"
        :active="dayIndex == index"
        v-for="(day, index) in days"
        @click="dayIndex = index"
      />
    </div>

    <CitySelect />
  </div>
</template>
<style scoped>
.weather__additional {
  padding: 20px;
}

.daycards {
  display: flex;
  gap: 12px;
  margin-block: 20px;
}
</style>
