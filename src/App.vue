<template>
  <div id="app">
    <h1>Random Cat Facts lol</h1>
    <button @click="getCatFact">Get Cat Fact</button>
    <p v-if="fact">{{ fact }}</p>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'App',
  data() {
    return {
      fact: ''
    }
  },
  methods: {
    async getCatFact() {
      try {
        const response = await axios.get('https://catfact.ninja/fact')
        this.fact = response.data.fact
      } catch (error) {
        console.error('Error fetching cat fact:', error)
      }
    }
  }
}
</script>

<style>
#app {
  text-align: center;
  margin-top: 100px;
  font-family: Arial, sans-serif;
}
button {
  padding: 10px 20px;
  font-size: 16px;
  cursor: pointer;
}
</style>
