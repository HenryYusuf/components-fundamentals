<script setup>
const props = defineProps({
  title: { type: String, default: "Default Plan", validator: (value) => value.startsWith("The") },
  selected: { type: Boolean, default: false },
})

const emit = defineEmits({
  selected: (value) => typeof value === 'string',
})

function selectPlan() {
  emit('selected', props.title)
}

</script>

<template>
  <div @click="selectPlan" class="plan" :class="{ 'active-plan': selected }">
    <div class="description">
      <span class="title"> {{ title }} </span>
    </div>
  </div>
</template>
