<script setup>
import { ref } from 'vue'
defineProps({ program: { type: Object, required: true } })
const liked = ref(false)
</script>

<template>
  <article class="card">
    <div class="media">
      <img :src="program.image" :alt="program.title" />
      <span class="tag">{{ program.tag }}</span>
      <button class="like" :class="{ on: liked }" @click="liked = !liked" aria-label="Kedvenc">
        <svg viewBox="0 0 24 24" width="16" height="16" :fill="liked ? 'var(--red)' : 'none'" stroke="var(--red)" stroke-width="2">
          <path d="M12 21s-8-5.3-8-11a4.5 4.5 0 0 1 8-2.8A4.5 4.5 0 0 1 20 10c0 5.7-8 11-8 11z" />
        </svg>
      </button>
    </div>
    <div class="body">
      <div class="meta">
        <span class="loc">📍 {{ program.location }}</span>
        <span class="rating">★ <b>{{ program.rating }}</b> ({{ program.reviews }})</span>
      </div>
      <h3>{{ program.title }}</h3>
      <div class="footer">
        <span class="duration">🕒 {{ program.duration }} perc</span>
        <span class="price">{{ program.price.toLocaleString('hu-HU') }} Ft</span>
      </div>
    </div>
  </article>
</template>

<style scoped>
.card {
  background: #fff; border-radius: var(--radius); overflow: hidden;
  box-shadow: 0 8px 24px rgba(20,27,77,.08); transition: transform .2s;
    }

.card:hover {
    transform: translateY(-4px);
    }

.media {
    position: relative; aspect-ratio: 16 / 10; 
    }

.media img {
    width: 100%; height: 100%; object-fit: cover; display: block;
    }

.tag {
  position: absolute; top: 12px; left: 12px;
  background: var(--yellow); color: var(--navy);
  font-size: 11px; font-weight: 600; padding: 4px 10px; border-radius: 999px;
    }

.like {
  position: absolute; top: 10px; right: 10px;
  width: 32px; height: 32px; border-radius: 50%; background: #fff;
  display: grid; place-items: center;
    }

.body {
    padding: 16px 18px 18px;
    }
    
.meta {
    display: flex; justify-content: space-between; font-size: 12px; color: var(--text-muted);
    }

.rating {
    color: var(--yellow);
    }

.rating b {
    color: var(--navy);
    }

h3 {
    font-size: 17px; font-weight: 500; margin: 10px 0 18px;
    }
    
.footer {
  display: flex; justify-content: space-between; align-items: center;
  border-top: 1px solid #eee; padding-top: 14px;
    }

.duration {
    font-size: 12px; color: var(--text-muted);
    }

.price {
    color: var(--red); font-weight: 700;
    }
    
</style>
