<script setup>

import { ref } from 'vue'
import EmployeeProfile from './components/EmployeeProfile.vue'
import ProjectList from './components/ProjectList.vue'

//1

const name = "Lovelyn Pojas"
const dept = "BSIT"
const position = "Student"
const id = 15093

//2
const task = ref(0)

function Complete(){
  task.value++
}

function Undo(){
  task.value--
}

//3

const image = "https://img.magnific.com/free-vector/hiring-agency-candidates-job-interview_1262-18940.jpg?semt=ais_hybrid&w=740&q=80"

//4

const project = ref(["project1", "project2", "project3", "project4", "project5"])

//5

const status= ref(true)

//6



</script>

<template>

  <h1>Employee Information System</h1>

  <img :src="image" width="120"/>

  <hr>

  <EmployeeProfile />

  <hr>

  <h1>Completed Tasks: {{ task }}</h1>
  <button @click="Complete">Complete Task</button>
  <button @click="Undo">Undo Task</button>

  <hr>

  <ul>
    <li v-for="proj in project" :key="project">{{ proj }}</li>
  </ul>

  <hr>

  <p :class="({actice : status})" v-if="status == true">Active</p>
  <p :class="({inactive : status})" v-else="status == false">Inactive</p>

  <hr>

    <p v-if="project.length >= 5">Senior Employee</p>
    <p v-else="project.length < 5">Junior Employee</p>




</template>

