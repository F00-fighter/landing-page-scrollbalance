<script setup>
import { ref } from 'vue'
import { WAITLIST_ENDPOINT } from '../config'
const email = ref(''), status = ref('idle')
async function submit() {
  status.value = 'loading'
  try {
    const r = await fetch(WAITLIST_ENDPOINT, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', Accept: 'application/json' },
      body: JSON.stringify({ email: email.value })
    })
    status.value = r.ok ? 'done' : 'error'
  } catch { status.value = 'error' }
}
</script>
<template>
  <p v-if="status==='done'" class="ok" role="status">Terima kasih! Kami akan kabari lewat email saat ScrollBalance siap dicoba.</p>
  <form v-else @submit.prevent="submit" class="wl">
    <label for="wl-email" class="sr">Email kampus atau pribadi</label>
    <input id="wl-email" v-model="email" type="email" required placeholder="nama@email.com" autocomplete="email" />
    <button class="btn btn-primary" :disabled="status==='loading'">{{ status==='loading' ? 'Mengirim…' : 'Gabung waitlist' }}</button>
    <p v-if="status==='error'" class="err" role="alert">Gagal mengirim. Periksa koneksi, lalu coba lagi.</p>
  </form>
</template>
<style scoped>
.wl{display:flex;gap:10px;flex-wrap:wrap;max-width:480px}
input{flex:1 1 220px;padding:14px 16px;border-radius:12px;border:1px solid var(--line);background:var(--bg);color:var(--text);font:inherit}
input::placeholder{color:#6f84a6}
.err{color:var(--red);width:100%;font-size:.9rem}
.ok{color:var(--teal);font-weight:600}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}
</style>
