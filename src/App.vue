<template>
  <div class="p-4 max-w-6xl mx-auto">
    <GlobalSearch v-model="quickFilterText" />
    <FilterDisplay
      :filters="activeFilters"
      @clearFilter="clearSingleFilter"
      @clearAll="clearAllFilters"
    />
    <ag-grid-vue
      class="ag-theme-alpine mt-4"
      style="height: 600px; width: 100%;"
      :columnDefs="columnDefs"
      :rowData="rowData"
      :defaultColDef="defaultColDef"
      :quickFilterText="quickFilterText"
      @filterChanged="updateActiveFilters"
      ref="agGridRef"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { AgGridVue } from 'ag-grid-vue3'
import GlobalSearch from './components/GlobalSearch.vue'
import FilterDisplay from './components/FilterDisplay.vue'

const quickFilterText = ref('')
const agGridRef = ref(null)
const activeFilters = ref({})

const rowData = ref([
  { name: 'Alice', email: 'alice@example.com', age: 30 },
  { name: 'Bob', email: 'bob@example.com', age: 25 },
  { name: 'Charlie', email: 'charlie@example.com', age: 35 },
])

const columnDefs = ref([
  { field: 'name', filter: 'agTextColumnFilter' },
  { field: 'email', filter: 'agTextColumnFilter' },
  { field: 'age', filter: 'agNumberColumnFilter' },
])

const defaultColDef = {
  sortable: true,
  filter: true,
  resizable: true,
  floatingFilter: true,
}

const updateActiveFilters = () => {
  const gridApi = agGridRef.value.api
  activeFilters.value = gridApi?.getFilterModel() || {}
}

const clearSingleFilter = (colId) => {
  agGridRef.value.api.getFilterInstance(colId, (filter) => {
    filter?.setModel(null)
    agGridRef.value.api.onFilterChanged()
  })
}

const clearAllFilters = () => {
  agGridRef.value.api.setFilterModel(null)
}
</script>
