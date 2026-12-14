<script setup>
import LogoMark from './LogoMark.vue'
const links = [
  { label: 'Programok', href: '#programok' },
  { label: 'Kalandtervező', href: '#tervezo' },
  { label: 'Program hirdetése', href: '#hirdetes' },
]
</script>

<template>
  <header class="header">
    <div class="container bar">
      <LogoMark />
      <nav class="nav">
        <a v-for="l in links" :key="l.label" :href="l.href">{{ l.label }}</a>
      </nav>
      <div class="actions">
        <a href="#login" class="login">Bejelentkezés</a>
        <button class="btn btn-red">Regisztráció</button>
      </div>
    </div>
  </header>
</template>

<style scoped>
.header {
    background: var(--cream); position: sticky; top: 0; z-index: 10;
    }

.bar {
    display: flex; align-items: center; justify-content: space-between; height: 76px;
    }

.nav {
    display: flex; gap: 32px; font-size: 14px; font-weight: 500;
    }

.nav a:hover {
    color: var(--red);
    }

.actions {
    display: flex; align-items: center; gap: 20px;
    }

.login {
    font-size: 14px; font-weight: 600;
    }
    
@media (max-width: 800px) {
    .nav { display: none; }
    }
</style>
