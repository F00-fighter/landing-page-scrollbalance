<script setup>
import { PROTOTYPE_URL } from '../config'
</script>
<template>
  <section id="cara-kerja" class="show">
    <div class="wrap">
      <div class="row">
        <div>
          <h2>Catat sekali, jatahmu dihitung sendiri</h2>
          <p class="t">Tambahkan jadwal kuliah dan deadline ke kalender akademik. ScrollBalance menghitung jatah scrolling harian dari jumlah dan urgensi tugasmu, jadi kamu tidak perlu mengatur timer.</p>
          <a href="#waitlist" class="lnk">Gabung waitlist →</a>
        </div>
        <div class="phone">
          <b>Kalender Akademik</b>
          <div class="week"><span v-for="d in [16,17,18,19,20,21,22]" :key="d" :class="{on:d===19}">{{ d }}</span></div>
          <div class="tile" style="border-color:var(--red)"><div class="spread"><b>Laporan Sprint</b><small style="color:var(--red)">Deadline</small></div><small>23.55 · 14j 55m lagi</small></div>
          <div class="tile"><div class="spread"><b>PPD</b><small>Agenda kuliah</small></div><small>11.00–11.50 · selesai</small></div>
        </div>
      </div>
      <div class="row flip" id="kendali">
        <div class="phone">
          <b>Jatah scrolling hari ini habis</b>
          <small>Kamu sudah scrolling 112 menit. Jatah hari ini 80 menit.</small>
          <div class="bar"><i style="width:71%"></i></div>
          <span class="btn btn-primary" style="text-align:center">Mulai belajar sekarang</span>
          <span class="btn btn-ghost" style="text-align:center">Ingatkan 10 menit lagi</span>
        </div>
        <div>
          <h2>Diingatkan, bukan dilarang</h2>
          <p class="t">Saat jatah habis, pengingat menjelaskan alasannya dan memberi pilihan: mulai belajar atau tunda 10 menit. Tidak ada aplikasi yang diblokir. Kamu yang memutuskan.</p>
          <a :href="PROTOTYPE_URL" target="_blank" rel="noopener" class="lnk">Coba prototipe →</a>
        </div>
      </div>
      <div class="row">
        <div>
          <h2>Lihat ke mana waktumu pergi</h2>
          <p class="t">TikTok dan Reels dicatat otomatis setelah kamu memberi izin, lalu digabung menjadi satu ringkasan harian.</p>
          <a href="#fitur" class="lnk">Lihat semua fitur →</a>
        </div>
        <div class="phone">
          <b>Rincian platform</b>
          <div><div class="spread"><small><i class="dot" style="background:#3fe0d0"></i>TikTok</small><small>1j 10m</small></div><div class="bar"><i style="width:62%;background:#3fe0d0"></i></div></div>
          <div><div class="spread"><small><i class="dot" style="background:#f0529c"></i>Instagram Reels</small><small>42m</small></div><div class="bar"><i style="width:38%;background:#f0529c"></i></div></div>
          <small style="color:var(--teal)">Izin akses penggunaan aktif</small>
        </div>
      </div>
    </div>
  </section>
</template>
<style scoped>
.show{background:var(--deep)}
.row{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:center;margin-bottom:96px}
.row:last-child{margin-bottom:0}
.row .phone{justify-self:center}
.flip>:first-child{order:0}
.week{display:flex;justify-content:space-between;background:var(--card);border-radius:12px;padding:10px;font-weight:600}
.week span{width:32px;height:36px;display:grid;place-items:center;border-radius:8px}
.week .on{background:var(--blue);color:#0a1424}
@media(max-width:820px){.row{grid-template-columns:1fr;gap:28px;margin-bottom:64px}.flip>:first-child{order:2}}
</style>
