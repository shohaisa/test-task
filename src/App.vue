<script setup lang="ts">
import UserBlockComponent from "./components/UserBlockComponent.vue";
import SelectedItemComponent from "./components/SelectedItemComponent.vue";
import ItemComponent from "./components/ItemComponent.vue";
import {ref} from "vue";
import type {Item} from "./interfaces/item";


const userItems: Item[] = [
  {
    "id": 1,
    "name": "Shoes 1"
  },
  {
    "id": 2,
    "name": "Shoes 2"
  },
  {
    "id": 3,
    "name": "Shoes 3"
  },
  {
    "id": 4,
    "name": "Shoes 4"
  },
  {
    "id": 5,
    "name": "T-shirt 1"
  },
  {
    "id": 6,
    "name": "T-shirt 2"
  },
  {
    "id": 7,
    "name": "T-shirt 3"
  },
  {
    "id": 8,
    "name": "T-shirt 4"
  }
]

const inventoryItems: Item[] = [
  {
    "id": 11,
    "name": "Jacket 1"
  },
  {
    "id": 12,
    "name": "Jacket 2"
  },
  {
    "id": 13,
    "name": "Jacket 3"
  },
  {
    "id": 14,
    "name": "Jacket 4"
  },
  {
    "id": 15,
    "name": "Hoodie 1"
  },
  {
    "id": 16,
    "name": "Hoodie 2"
  },
  {
    "id": 17,
    "name": "Hoodie 3"
  },
  {
    "id": 18,
    "name": "Hoodie 4"
  }
]

const selectedItem = ref<Item | null>(null);

const userSelectedItems = ref<Item[]>([])

const maximum = ref(false)
const selectUserItems = (el: Item) => {
  if (userSelectedItems.value.length >= 6) {
    maximum.value = true
    setTimeout(() => {
      maximum.value = false
    },3000)
  } else {
    maximum.value = false
    userSelectedItems.value.push(el)
  }

}
const selectItem = (el: Item) => {
  selectedItem.value = el
}

const removeUserItem = (el: Item) => {
  const index = userSelectedItems.value.findIndex(item => item.id === el.id);
  if (index !== -1) {
    userSelectedItems.value.splice(index, 1);
    maximum.value = false;
  }
}
</script>

<template>
  <div class="inventory">
    <div class="inventory-header">
      <div class="inventory-header__item">
        <UserBlockComponent @removeItem="removeUserItem" :items="userSelectedItems" />
        <div v-if="maximum" class="max">maximum: 6</div>
      </div>
      <div class="inventory-header__item">
        <SelectedItemComponent :selected-item="selectedItem"/>
      </div>

    </div>
    <div class="inventory-body">
      <div class="inventory-body__block">
        <ItemComponent @onSelected="selectUserItems" :items="userItems" />
      </div>
      <div class="inventory-body__block">
        <ItemComponent @onSelected="selectItem" :items="inventoryItems"/>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.inventory {
  width: 1000px;
  border: 2px solid #000;
  padding: 20px;

  &-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 15px;

    &__item {
      width: 300px;
      border: 2px solid #000000;
      height: 250px;

      .max {
        color: red;
      }
    }
  }

  &-body {
    display: flex;
    justify-content: space-between;

    &__block {
      border: 2px solid #000000;
      width: 40%;
      height: 600px;
    }
  }
}
</style>
