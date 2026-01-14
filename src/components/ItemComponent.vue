<script setup lang="ts">
import type {Item} from "../interfaces/item";

const props = defineProps<{
  items: Item[]
}>()

const emit = defineEmits<{
  (e: 'onSelected', item: Item): void
}>()

const selectItem = (item: Item) => {
  emit('onSelected', item)
}
</script>

<template>
  <div  class="block">
    <div
        @click="selectItem(item)"
        v-for="item in props.items"
        :key="item.id"
        class="block-item"
    >
      {{item.name}}
    </div>
  </div>
</template>

<style scoped lang="scss">
.block {
  display: flex;
  flex-wrap: wrap;

  &-item {
    margin: 13px;
    width: 70px;
    height: 70px;
    display: flex;
    justify-content: center;
    align-items: center;
    border: 2px solid #000000;
    cursor: pointer;
  }
}
</style>