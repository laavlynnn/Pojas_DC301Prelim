<script setup>
const project = ref(["project1", "project2", "project3", "project4", "project5"])
</script>

<template>

     <ul>
    <li v-for="proj in project" :key="project">{{ proj }}</li>
  </ul>
  
</template>