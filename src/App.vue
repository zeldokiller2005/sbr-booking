<script setup>
import TheHeader from './components/TheHeader.vue'
import Hero from './components/Hero.vue'
import TeamGrid from './components/TeamGrid.vue'
import BookingInfo from './components/BookingInfo.vue'
import TheFooter from './components/TheFooter.vue'
</script>

<template>
  <div>
    <TheHeader />
    <Hero />
    <TeamGrid />
    <BookingInfo />
    <TheFooter />
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f4f6f8;
}
</style>