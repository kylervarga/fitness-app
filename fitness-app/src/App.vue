<script setup>
  // Vue functions
import {ref, onMounted } from "vue"

// API base url 
const base_url = "https://api.gymfit-api.com/v2/";
const exersises = ref([]);
const API_KEY = import.meta.env.GYMFIT_API_KEY

// Fetch excersise data from GymFit API
async function fetchExercises(){

    const response = await fetch('https://api.gymfit-api.com/v2/exercises/search?query=bench%20press&limit=20&offset=0&muscleRole=target&sort=relevance&include=default&group=false&suggest=false&facets=false', {
  headers: {
    'X-API-KEY': API_KEY
  }


})
console.log(response)
}
</script>

<template>
  <h1>You did it!</h1>
  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentation
  </p>
</template>

<style scoped></style>
