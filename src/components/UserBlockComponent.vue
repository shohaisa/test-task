<script setup lang="ts">
import ItemComponent from "./ItemComponent.vue";
import {Item} from "../interfaces/item";

const props = defineProps(['items'])

const emit = defineEmits<{
  (e: 'removeItem', item: Item): void
}>()
const removeItem = (el: Item) => {
  emit('removeItem', el)
}

</script>

<template>
  <div class="block">
    <div class="items">
      <ItemComponent
        :items="props.items"
        @onSelected="removeItem"
    />
    </div>
    <div class="length">selected: {{props.items.length}}</div>
  </div>
</template>

<style scoped lang="scss">
.items {
  height: 200px;
}
</style>