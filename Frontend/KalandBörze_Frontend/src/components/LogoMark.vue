<template>
  <a href="/" class="logo">
    <img class="mark" src="/images/Projekt_logo.png" alt="" />
    <span class="name">Kaland<b>Börze</b></span>
  </a>
</template>

<style scoped>
.logo {
    display: flex; align-items: center; gap: 8px;
    }

.mark {
    width: 40px; height: 40px; object-fit: contain;
    }

.name {
    font-size: 15px;
}

.name b {
    font-weight: 500; color: var(--red);
    }
</style>
