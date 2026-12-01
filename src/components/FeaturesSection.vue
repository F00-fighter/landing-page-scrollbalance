<script setup>
const f = [
  ['Jadwal dan deadline','Kalender akademik dengan daftar agenda per tanggal dan tombol tandai selesai.','<rect x="3" y="5" width="18" height="16" rx="2"/><path d="M3 10h18M8 3v4M16 3v4"/>'],
  ['Jatah otomatis','Durasi scrolling harian dihitung dari jadwal, jumlah tenggat, dan prioritas tugas.','<path d="M4 7h10M18 7h2M4 17h2M10 17h10"/><circle cx="16" cy="7" r="2"/><circle cx="8" cy="17" r="2"/>'],
  ['Pengingat kontekstual','Muncul saat jatah habis dan menjelaskan alasannya, misalnya deadline mendekat.','<path d="M6 16v-5a6 6 0 0 1 12 0v5l2 2H4zM10 21h4"/>'],
  ['Pelacak TikTok dan Reels','Durasi tercatat otomatis dan digabung dalam satu ringkasan harian.','<path d="M4 20V10M10 20V4M16 20v-8M22 20H2"/>'],
  ['Pilihan tindakan','Mulai sesi belajar, tunda 10 menit, atau lihat detail tugas dari pengingat.','<circle cx="12" cy="12" r="9"/><path d="M8 12l3 3 5-6"/>'],
  ['Kendali di tanganmu','Sesuaikan jatah kapan saja. Tidak ada pemblokiran paksa.','<path d="M12 3l8 3v6c0 5-3.5 8-8 9-4.5-1-8-4-8-9V6z"/>']
]
</script>
<template>
  <section id="fitur" class="feat">
    <div class="wrap">
      <h2>Fitur</h2>
      <p class="t sub">Semua yang kamu perlukan untuk scrolling dengan seimbang:</p>
      <div class="g">
        <div v-for="x in f" :key="x[0]" class="it">
          <span class="ic"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#eaf1fb" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" v-html="x[2]"></svg></span>
          <h3>{{ x[0] }}</h3><p>{{ x[1] }}</p>
        </div>
      </div>
    </div>
  </section>
</template>
<style scoped>
.feat{text-align:center;background:linear-gradient(var(--deep),#070d18)}
.sub{margin:0 auto 56px}
.g{display:grid;grid-template-columns:repeat(3,1fr);gap:56px 32px}
.ic{display:inline-grid;place-items:center;width:64px;height:64px;border-radius:50%;background:var(--bg2);margin-bottom:14px}
.it p{color:var(--muted);font-size:.9rem;max-width:28ch;margin:0 auto}
@media(max-width:820px){.g{grid-template-columns:1fr 1fr}}@media(max-width:520px){.g{grid-template-columns:1fr}}
</style>
