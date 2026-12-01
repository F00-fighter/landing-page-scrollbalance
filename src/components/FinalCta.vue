<script setup>
import WaitlistForm from './WaitlistForm.vue'
import { PROTOTYPE_URL } from '../config'
</script>
<template>
  <section class="end" id="gabung">
    <div class="wrap row">
      <div><h2>Siap scrolling dengan seimbang?</h2><p class="t">Masukkan email dan kami kabari saat ScrollBalance siap dicoba.</p></div>
      <div><WaitlistForm /><p class="also">Atau <a :href="PROTOTYPE_URL" target="_blank" rel="noopener">coba prototipenya dulu</a></p></div>
    </div>
  </section>
</template>
<style scoped>
.end{background:#070d18;padding:72px 0}
.row{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
.also{margin-top:14px;color:var(--muted);font-size:.9rem}.also a{color:var(--blue)}
@media(max-width:820px){.row{grid-template-columns:1fr}}
</style>
