<script setup>
import HelloWorld from './components/HelloWorld.vue'
import home from './components/home.vue';
import about from './components/about.vue';
import { RouterLink } from 'vue-router';

</script>



<template>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css">
  <nav class="navbar navbar-expand-lg navbar-light bg-light">
     <a class="navbar-brand" href="#">Navbar</a>
    <RouterLink to="/"><button>Home</button></RouterLink>
    <router-link to="/about"><button>About</button></router-link>
  </nav>
  
  <!-- <HelloWorld msg="Vite + Vue" /> -->
  <router-view></router-view>
</template>

<style scoped>

</style>
