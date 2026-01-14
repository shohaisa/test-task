<script setup lang="ts">

const props = defineProps(['selectedItem'])

</script>

<template>
  <div style="display: flex; align-items: center; justify-content: center">
    <h1>{{props.selectedItem ? props.selectedItem.name : 'Not selected'}}</h1>
  </div>
</template>
