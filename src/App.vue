<script setup>
import './assets/main.css'
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import StorySection from './components/StorySection.vue'
import ShowcaseSection from './components/ShowcaseSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import FinalCta from './components/FinalCta.vue'
import FooterSection from './components/FooterSection.vue'
</script>
<template>
  <NavBar />
  <main>
    <HeroSection />
    <StorySection />
    <ShowcaseSection />
    <FeaturesSection />
    <FinalCta />
  </main>
  <FooterSection />
</template>
