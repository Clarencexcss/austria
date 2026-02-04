<script setup>
import HeaderComponent from './components/HeaderComponent.vue'
</script>

<template>
  <div id="app">
    <HeaderComponent />
    <router-view />
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background-color: #f8f9fa;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.6;
  color: #333;
}

#app {
  min-height: 100vh;
  background-color: #ffffff;
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
  margin: 20px auto;
  max-width: 1200px;
  border-radius: 10px;
  overflow: hidden;
}
</style>
