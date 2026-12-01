<script setup>
import WaitlistForm from './WaitlistForm.vue'
import { PROTOTYPE_URL } from '../config'
</script>
<template>
  <section id="top" class="hero">
    <div class="wrap grid">
      <div>
        <div class="brand">
          <svg width="44" height="44" viewBox="0 0 24 24" fill="none" stroke="#63a8f2" stroke-width="1.8" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg>
          ScrollBalance
        </div>
        <h1>Scroll sepuasnya, tanpa lupa deadline.</h1>
        <p class="t">Teman scrolling untuk mahasiswa. Ia tahu jadwal kuliah dan tugasmu, lalu menentukan jatah TikTok dan Reels hari ini.</p>
        <div class="stats">
          <div><small>Jatah hari ini</small><b>1j 20m</b></div>
          <div><small>Deadline minggu ini</small><b>3</b></div>
        </div>
        <div id="waitlist"><WaitlistForm /></div>
        <p class="also">Sambil menunggu: <a :href="PROTOTYPE_URL" target="_blank" rel="noopener">coba prototipe di Figma</a></p>
      </div>
      <div class="art" aria-label="Contoh tampilan dashboard ScrollBalance">
        <div class="phone">
          <small>Rabu, 18 November 2026</small>
          <b style="font-size:1.4rem">Halo, User</b>
          <div class="tile"><small>Jatah scrolling hari ini</small><b style="font-size:2rem">1j 20m</b>
            <div class="bar"><i style="width:58%"></i></div>
            <div class="spread"><small>Terpakai 1j 52m</small><small>Jatah 3j 12m</small></div></div>
          <div class="week"><span v-for="d in [16,17,18,19,20,21,22]" :key="d" :class="{on:d===19}">{{ d }}</span></div>
        </div>
      </div>
    </div>
    <a href="#cerita" class="more">Pelajari lebih lanjut<br>⌄</a>
  </section>
</template>
<style scoped>
.hero{padding:72px 0 28px;background:radial-gradient(ellipse 70% 60% at 70% 30%,rgba(99,168,242,.22),transparent 70%),linear-gradient(var(--bg),var(--deep))}
.grid{display:grid;grid-template-columns:1.1fr .9fr;gap:48px;align-items:center}
.brand{display:flex;align-items:center;gap:12px;font-size:1.7rem;font-weight:800;letter-spacing:-.02em;margin-bottom:22px}
h1{margin-bottom:16px}
.stats{display:flex;gap:36px;margin:26px 0}
.stats small{display:block;color:var(--muted);font-size:.75rem}
.stats b{font-size:1.6rem}
.also{margin-top:16px;color:var(--muted);font-size:.9rem}
.also a{color:var(--blue)}
.art{display:grid;justify-items:center}
.week{display:flex;justify-content:space-between;background:var(--card);border-radius:12px;padding:10px;font-weight:600}
.week span{width:32px;height:36px;display:grid;place-items:center;border-radius:8px}
.week .on{background:var(--blue);color:#0a1424}
.more{display:block;text-align:center;color:var(--muted);font-size:.8rem;margin-top:48px;text-decoration:none}
@media(max-width:820px){.grid{grid-template-columns:1fr}}
</style>