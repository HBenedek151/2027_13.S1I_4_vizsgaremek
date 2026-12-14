<script setup>
import LogoMark from './LogoMark.vue'
const year = new Date().getFullYear()
</script>

<template>
  <footer class="footer">
    <div class="container inner">
      <LogoMark class="logo" />
      <p>Kapcsolatot teremtünk. A fizetés mindig a szolgáltatónál történik.</p>
      <small>© {{ year }} KalandBörze</small>
    </div>
  </footer>
</template>

<style scoped>
.footer {
    background: var(--navy); color: #c9cce0; padding: 28px 0; font-size: 12px;
    }

.inner {
    display: flex; justify-content: space-between; align-items: center; gap: 16px; flex-wrap: wrap;
    }

.logo :deep(.name) {
    color: #fff;
    }
</style>
