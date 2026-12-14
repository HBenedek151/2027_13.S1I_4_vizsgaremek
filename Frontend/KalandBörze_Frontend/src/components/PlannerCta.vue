<template>
  <section class="cta" id="tervezo">
    <div class="container inner">
      <div>
        <span class="eyebrow">Kalandtervező</span>
        <h2>Egy egész nap, pár válaszból.</h2>
      </div>
      <button class="btn btn-yellow">Tervezzünk együtt</button>
    </div>
  </section>
</template>

<style scoped>
.cta {
    background: var(--red); color: #fff; padding: 72px 0;
    }

.inner {
    display: flex; justify-content: space-between; align-items: center; gap: 24px; flex-wrap: wrap;
    }

.eyebrow {
    color: var(--yellow);
    }

h2 {
    font-size: clamp(30px, 4vw, 44px); font-weight: 500; margin-top: 12px; letter-spacing: -.02em;
    }
</style>
