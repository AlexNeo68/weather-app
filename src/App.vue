<script setup>
import Stat from "./components/Stat.vue";
import CitySelect from "./components/CitySelect.vue";

import { computed, onMounted, provide, ref, watch } from "vue";
import DayCard from "./components/DayCard.vue";
import { API_ENDPOINT, cityProvide, dayIndexProvide } from "./constants";
import LeftPane from "./components/LeftPane.vue";
import RightPane from "./components/RightPane.vue";

const data = ref([]);

const current = computed(() => {
  if (!data.value) return null;
  return data.value.forecast?.forecastday[dayIndex.value];
});

const API_URL = `${API_ENDPOINT}/forecast.json`;

const city = ref("Тамбов");
const dayIndex = ref(0);

provide(cityProvide, city);
provide(dayIndexProvide, dayIndex);

const errorMap = new Map([[1006, "Город не найден"]]);

const errorMessage = computed(() => {
  if (data.value.error) {
    return errorMap.get(data.value.error.code);
  }
  return "";
});

const getWeather = async (city) => {
  const params = new URLSearchParams({
    lang: "ru",
    days: 3,
    key: "8c0baf200ff04e9bad351048250507",
    q: city,
  });
  const res = await fetch(`${API_URL}?` + params.toString());
  data.value = await res.json();
};

watch(city, (newCity) => {
  getWeather(newCity);
});

onMounted(() => {
  getWeather(city.value);
});
</script>

<template>
  <main>
    <div class="weather">
      <LeftPane v-if="current" :current="current" :location="data.location" />
      <RightPane
        v-if="current"
        :current="current"
        :days="data.forecast.forecastday"
        :error="errorMessage"
      />
    </div>
  </main>
</template>

<style scoped>
main {
  background-color: #33032f;
  border-radius: 16px;
  padding: 45px;
}
.weather {
  display: grid;
  grid-template-columns: 1fr 2fr;
}
</style>
