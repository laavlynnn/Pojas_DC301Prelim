<script setup>
import { ref } from 'vue'

const name = "Lovelyn Pojas"
const dept = "BSIT"
const position = "Student"
const id = 15093
</script>

<template>
    <h1>Employee name: {{ name }}</h1>
    <h2>Department: {{ dept }}</h2>
    <h3>Position: {{ position }}</h3>
    <p> Employee ID: {{ id }}</p>
</template>
