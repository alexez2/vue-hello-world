<template>
  <h1>{{ message }}</h1>
</template>

<script setup>

import { ref } from 'vue' 

const message = ref("Hello World from Vue 3 🚀")

</script>

<style>
h1 {
  text-align: center;
  margin-top: 50px;
  color: #42b983;
}
</style>
