<script setup>
import Button from "@/components/Button.vue";
import IconLocation from "@/components/icons/IconLocation.vue";
import { inject, ref } from "vue";
import Input from "./Input.vue";
import { cityProvide } from "../constants";

const edit = ref(false);

const city = inject(cityProvide);

const cityInput = ref(city.value);

const selectCity = () => {
  city.value = cityInput.value;
  edit.value = false;
};
</script>

<template>
  <div class="city-form" v-if="edit">
    <Input v-model="cityInput" @keyup.enter="selectCity" />
    <Button @click="selectCity">
      <span>Сохранить</span>
    </Button>
  </div>
  <template v-else>
    <Button @click="edit = true">
      <IconLocation />
      <span>Изменить город</span>
    </Button>
  </template>
</template>
<style scoped>
.city-form {
  display: flex;
  align-items: center;
  gap: 7px;
}
</style>
