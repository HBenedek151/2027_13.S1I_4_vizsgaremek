<script setup>
import ProgramCard from './ProgramCard.vue'

const programs = [
  { id: 1, tag: 'Népszerű', title: 'Tisza-parti kajaktúra', location: 'Tiszaalpár',
    rating: 4.9, reviews: 86, duration: 150, price: 6900, image: '/images/kajaktura.jpg' },
  { id: 2, tag: 'Esőbiztos', title: 'Rejtélyek Háza', location: 'Kiskunfélegyháza',
    rating: 4.8, reviews: 124, duration: 90, price: 4500, image: '/images/rejtelyekhaza.jpg' },
  { id: 3, tag: 'Új', title: 'Naplemente piknik', location: 'Ópusztaszer',
    rating: 4.7, reviews: 63, duration: 180, price: 3900, image: '/images/naplementepicnik.jpg' },
]
</script>

<template>
  <section class="favorites" id="programok">
    <div class="container">
      <div class="head">
        <div>
          <span class="eyebrow">Felfedezésre fel</span>
          <h2>Hétvégi kedvencek</h2>
        </div>
        <a href="#osszes" class="all">Összes program →</a>
      </div>
      <div class="grid">
        <ProgramCard v-for="p in programs" :key="p.id" :program="p" />
      </div>
    </div>
  </section>
</template>

<style scoped>
.favorites {
    padding: 80px 0 90px;
    }

.head {
    display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 32px;
    }

h2 { 
    font-size: clamp(32px, 4vw, 44px); font-weight: 500; margin-top: 10px; letter-spacing: -.02em;
    }

.all {
    color: var(--red); font-size: 14px; font-weight: 600;
    }

.grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px;
    }

@media (max-width: 900px) { 
    .grid { grid-template-columns: 1fr; }
    }
</style>
