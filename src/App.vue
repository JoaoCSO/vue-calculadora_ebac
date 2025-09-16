<template>
  <div id="app">
    <h1>🧮 Calculadora Aritmética (Vite + Vue 3)</h1>
    <Calculator />
  </div>
</template>

<script>
import Calculator from './components/Calculator.vue'

export default {
  name: 'App',
  components: {
    Calculator
  }
}
</script>

<style>
#app {
  font-family: Arial, Helvetica, sans-serif;
  text-align: center;
  margin: 32px;
}
h1 { margin-bottom: 20px; color: #222; }
</style>