<script setup>
import AppHeader from './components/AppHeader.vue'
import HeroSection from './components/HeroSection.vue'
import WeekendFavorites from './components/WeekendFavorites.vue'
import PlannerCta from './components/PlannerCta.vue'
import AppFooter from './components/AppFooter.vue'
</script>

<template>
  <AppHeader />
  <main>
    <HeroSection />
    <WeekendFavorites />
    <PlannerCta />
  </main>
  <AppFooter />
</template>
