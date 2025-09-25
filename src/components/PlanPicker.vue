<script setup>
import { ref } from 'vue';
import CoffeePlan from './CoffeePlan.vue';

const plans = ref(['The Witcher', 'The Wizard', 'The Demigod']);

const selectedCoffeePlan = ref();

function handleSelectedPlan(title) {
  selectedCoffeePlan.value = title
}

</script>

<template>
  <div class="plans">
    <CoffeePlan v-for="(plan, index) in plans" :key="index" :title="plan" :selected="selectedCoffeePlan === plan"
      @selected="handleSelectedPlan" />
  </div>
</template>
