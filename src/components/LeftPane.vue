<script setup>
import { computed } from "vue";
import IconLocation from "../components/icons/IconLocation.vue";

const { current } = defineProps({
  location: Object,
  current: Object,
});

const indexHour = computed(() => {
  return parseInt(new Date().toLocaleTimeString("ru-RU", { hour: "numeric" }));
});
</script>

<template>
  <div class="weather__card">
    <div class="weather__location">
      <div><IconLocation color="#fff" :size="54" /></div>
      <div>{{ location.country }}, {{ location.name }}</div>
    </div>
    <div class="weather__card_top">
      <div class="day">
        {{
          new Date(location.localtime_epoch * 1000).toLocaleTimeString(
            "ru-RU",
            {
              weekday: "long",
            }
          )
        }}
      </div>
      <div class="date">
        {{ new Date(current.date).toLocaleDateString("ru-RU") }}
      </div>
    </div>
    <div class="weather__card_bottom">
      <div class="icon">
        <img :src="current.hour[indexHour].condition.icon" alt="" />
      </div>
      <div class="temp">{{ current.hour[indexHour].temp_c }}°С</div>
      <div class="how">{{ current.hour[indexHour].condition.text }}</div>
    </div>
  </div>
</template>
<style scoped>
.weather__location {
  display: flex;
  gap: 7px;
}
</style>
