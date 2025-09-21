<template>
  <n-card class="w-full" title="Hello Naive UI">

    <div v-for="(item, index) in inputs" :key="index" class="flex gap-2 mb-2">
      <n-input v-model:value="item.name" />
      <n-input v-model:value="item.description" />
      <n-button @click="removeInput(index)">remove</n-button>
    </div>

    <n-button @click="addInput">add</n-button>



  </n-card>
  <n-button @click="log">Log</n-button>

</template>

<script setup>
import { ref } from 'vue'
import { NCard, NButton, NInput } from 'naive-ui'

const inputs = ref([
  {
    name: '',
    description: ''
  }
])


const addInput = () => {
  inputs.value.push({
    name: '',
    description: ''
  })
}

const removeInput = (index) => {
  inputs.value.splice(index, 1)
}

const log = () => {
  console.log(inputs.value)
}
</script>
