<script setup>
import { ref } from 'vue'

const what = ref('')
const where = ref('')
const newCount = 184

function search() {
  console.log('Keresés:', { what: what.value, where: where.value })
}
</script>

<template>
  <section class="hero">
    <div class="shape red"></div>
    <div class="shape yellow"></div>

    <div class="container grid">
      <div class="copy">
        <span class="pill">✦ Tervezz kevesebbet. Élj többet.</span>
        <h1>Menjünk<br /><span>valahová!</span></h1>
        <p>
          Fedezz fel helyi élményeket, vagy bízd ránk az egész nap megtervezését.
          Kalandok barátokkal, családdal — a saját ritmusodban.
        </p>
      </div>

      <div class="photo-wrap">
        <img src="/images/kajak.jpg" alt="Kajakozók a vízen" />
        <div class="badge">
          <small>Ezen a héten</small>
          <strong>{{ newCount }} új kaland</strong>
        </div>
      </div>
    </div>

    <div class="container">
      <form class="search" @submit.prevent="search">
        <label class="field">
          <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="var(--red)" stroke-width="2">
            <circle cx="11" cy="11" r="7" /><path d="m20 20-3.5-3.5" />
          </svg>
          <input v-model="what" placeholder="Mit csinálnál?" />
        </label>
        <span class="divider"></span>
        <label class="field">
          <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="var(--red)" stroke-width="2">
            <path d="M12 21s-7-6.2-7-12a7 7 0 0 1 14 0c0 5.8-7 12-7 12z" /><circle cx="12" cy="9" r="2.5" />
          </svg>
          <input v-model="where" placeholder="Hol?" />
        </label>
        <button type="submit" class="btn btn-red">Keresés</button>
      </form>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative; overflow: hidden;
  background: var(--navy); color: #fff; padding: 56px 0 56px;
}

.shape { 
    position: absolute; border-radius: 50%; pointer-events: none;
    }

.shape.red { 
    width: 520px; height: 520px; background: var(--red); top: -160px; right: -200px;
    }

.shape.yellow {
  width: 420px; height: 420px; left: -160px; bottom: -220px;
  border: 70px solid var(--yellow); background: transparent;
  }
  
.grid {
  position: relative; display: grid; grid-template-columns: 1.1fr 1fr;
  gap: 40px; align-items: center;
    }
    
.pill {
  display: inline-block; padding: 8px 14px; border-radius: 999px;
  background: rgba(255,255,255,.1); color: var(--yellow);
  font-size: 11px; font-weight: 700; letter-spacing: .14em; text-transform: uppercase;
    }

h1 {
    font-size: clamp(44px, 6vw, 72px); line-height: 1; font-weight: 500; margin: 22px 0; letter-spacing: -.02em;
    }

h1 span {
    color: var(--yellow);
    }

.copy p {
    max-width: 460px; line-height: 1.7; color: #c9cce0; font-size: 15px;
    }

.photo-wrap {
    position: relative; justify-self: end; width: 100%; max-width: 440px;
    }

.photo-wrap img {
  width: 100%; aspect-ratio: 1 / 0.9; object-fit: cover; display: block;
  border-radius: 28px; border: 6px solid rgba(255,255,255,.15);
    }

.badge {
  position: absolute; left: -24px; bottom: -20px;
  background: var(--green); color: var(--navy);
  padding: 12px 16px; border-radius: 14px; box-shadow: 0 10px 24px rgba(0,0,0,.25);
    }

.badge small {
    display: block; font-size: 11px;
    }

.badge strong {
    font-size: 18px; font-weight: 500;
    }

.search {
  position: relative; margin-top: 48px;
  display: flex; align-items: center; gap: 12px;
  background: #fff; border-radius: 999px; padding: 8px 8px 8px 24px;
  box-shadow: 0 12px 30px rgba(0,0,0,.25);
    }

.field {
    flex: 1; display: flex; align-items: center; gap: 10px;
    }

.field input {
    border: none; outline: none; width: 100%; font: inherit; font-size: 14px; color: var(--navy);
    }

.divider {
    width: 1px; height: 28px; background: #e4e4ea;
    }

@media (max-width: 800px) {
  .grid { grid-template-columns: 1fr; }
  .photo-wrap { justify-self: center; }
  .search { flex-direction: column; border-radius: 20px; padding: 16px; align-items: stretch; }
  .divider { display: none; }
    }
</style>
