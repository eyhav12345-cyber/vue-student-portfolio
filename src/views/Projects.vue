<script setup>
import { ref } from 'vue'

const projects = ref([
  { number: '01', title: 'Student Portfolio', type: 'WEB DEVELOPMENT', description: 'A personal website to introduce myself, share my skills, and present my work.', tags: ['Vue 3', 'Vue Router', 'CSS'] },
  { number: '02', title: 'Product List UI', type: 'FRONTEND PRACTICE', description: 'A simple product listing interface displaying product names, prices, and details.', tags: ['HTML', 'CSS', 'JavaScript'] },
  { number: '03', title: 'Learning Dashboard', type: 'UI CONCEPT', description: 'A clean dashboard concept for organizing learning goals and tracking progress.', tags: ['Design', 'Responsive UI'] },
])
</script>

<template>
  <section class="page-wrap inner-page">
    <p class="eyebrow">THINGS I'VE BEEN BUILDING</p>
    <h1 class="page-title">My <span>Projects.</span></h1>
    <p class="lead">A few practice projects and ideas from my learning journey.</p>

    <div class="project-grid">
      <article v-for="project in projects" :key="project.number" class="project-card">
        <div class="project-visual"><span>{{ project.number }}</span><div class="visual-symbol">&lt; / &gt;</div><span class="visual-label">PROJECT PREVIEW</span></div>
        <div class="project-content">
          <p class="eyebrow">{{ project.type }}</p>
          <h2>{{ project.title }}</h2>
          <p class="muted">{{ project.description }}</p>
          <div class="tags"><span v-for="tag in project.tags" :key="tag">{{ tag }}</span></div>
        </div>
      </article>
    </div>
    <div class="project-footnote"><span>✳</span> More projects coming soon. I'm always learning something new.</div>
  </section>
</template>
