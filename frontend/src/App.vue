<script setup>
import { computed, ref } from 'vue'
import Home from './views/Home.vue'
import Sprints from './views/Sprints.vue'

const pages = { home: Home, sprints: Sprints }
const page = ref(location.hash.slice(1) || 'home')
window.addEventListener('hashchange', () => (page.value = location.hash.slice(1) || 'home'))
const view = computed(() => pages[page.value] ?? Home)
</script>

<template>
  <main>
    <nav>
      <strong>Victor Dashboard</strong>
      <a href="#home" :class="{ active: page === 'home' }">Home</a>
      <a href="#sprints" :class="{ active: page === 'sprints' }">Sprints</a>
    </nav>
    <component :is="view" />
  </main>
</template>
