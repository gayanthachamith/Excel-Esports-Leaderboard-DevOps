<template>
  <section class = "toolbar">
  <input :value ="modelValue" @input ="$emit('update:modelValue', $event.target.value)" type = "text" placeholder ="Search players name or country... " class ="search-input"/>
  </section>
</template>

<script setup>
defineProps({
  modelValue: {
    type: String,
    default: ''
  }
})

defineEmits(['update:modelValue'])
</script>

<style scoped>
.toolbar {
  margin-bottom: 24px;
}

.search-input {
  width: 100%;
  padding: 14px 16px;
  border-radius: 12px;
  border: none;
  outline: none;
  font-size: 1rem;
}
</style>

