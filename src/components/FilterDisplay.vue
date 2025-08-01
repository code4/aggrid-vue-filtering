<template>
  <div v-if="filters && Object.keys(filters).length" class="flex flex-wrap gap-2 my-2">
    <div
      v-for="(filter, colId) in filters"
      :key="colId"
      class="bg-gray-200 px-3 py-1 rounded-full flex items-center"
    >
      <span class="mr-2 font-medium">{{ colId }}:</span>
      <span class="mr-2">{{ formatFilter(filter) }}</span>
      <button @click="$emit('clearFilter', colId)">✕</button>
    </div>
    <button @click="$emit('clearAll')" class="ml-4 text-sm underline text-red-600">Clear All</button>
  </div>
</template>

<script setup>
const props = defineProps(['filters'])
const emit = defineEmits(['clearFilter', 'clearAll'])

function formatFilter(filterModel) {
  const model = filterModel?.filterModel
  if (!model) return ''
  const type = Object.keys(model)[0]
  const value = model[type]
  return typeof value === 'object' ? `${value.filter} ${value.type}` : value
}
</script>
