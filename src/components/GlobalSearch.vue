<template>
  <div class="mb-2">
    <input
      v-model="modelValue"
      @input="$emit('update:modelValue', modelValue)"
      type="text"
      class="border rounded p-2 w-full"
      placeholder="Search across all columns..."
    />
  </div>
</template>

<script setup>
defineProps(['modelValue'])
defineEmits(['update:modelValue'])
</script>
