<script setup>
import { ref } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const menuOpen = ref(false)
</script>

<template>
  <div class="site-shell">
    <header class="topbar">
      <RouterLink class="brand" to="/" @click="menuOpen = false">
        <span class="brand-mark">S</span>
        <span>STUDENT<span class="brand-light">.PORTFOLIO</span></span>
      </RouterLink>
      <button class="menu-toggle" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">☰</button>
      <nav :class="{ 'nav-open': menuOpen }">
        <RouterLink to="/" :class="{ active: route.path === '/' }" @click="menuOpen = false">Home</RouterLink>
        <RouterLink to="/about" :class="{ active: route.path === '/about' }" @click="menuOpen = false">About</RouterLink>
        <RouterLink to="/projects" :class="{ active: route.path === '/projects' }" @click="menuOpen = false">Projects</RouterLink>
      </nav>
    </header>

    <main>
      <RouterView />
    </main>

    <footer>
      <span>© 2026 Student Portfolio</span>
      <span>Built with Vue 3 + Vite</span>
    </footer>
  </div>
</template>
