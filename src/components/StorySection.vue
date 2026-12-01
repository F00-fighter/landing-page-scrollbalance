<template>
  <section id="cerita" class="story">
    <span class="chip" style="left:6%;top:8%"><i class="dot" style="background:#3fe0d0"></i>TikTok 1j 10m</span>
    <span class="chip" style="left:16%;top:56%"><i class="dot" style="background:#f0626a"></i>Laporan Sprint, 23.55</span>
    <span class="chip" style="left:3%;top:82%">PPD 11.00–11.50</span>
    <span class="chip" style="right:7%;top:12%"><i class="dot" style="background:#f0529c"></i>Reels 42m</span>
    <span class="chip" style="right:14%;top:58%">Pukul 21.50. Masih scrolling?</span>
    <span class="chip" style="right:4%;top:84%">Rencana tidur 21.00</span>
    <div class="mid">
      <h2>Niatnya 10 menit. Tahu-tahu sudah jam 21.50.</h2>
      <p class="t">Jihad berencana tidur pukul 21.00, tetapi mulai menonton Shorts sejak 20.30. Satu usapan jari selalu membawa ke video berikutnya, jadi tidak ada titik berhenti. Timer bawaan terasa seperti larangan, dan mengaturnya setiap hari itu repot.</p>
      <a href="#cara-kerja" class="lnk">Lihat cara ScrollBalance membantu →</a>
    </div>
  </section>
</template>
<style scoped>
.story{position:relative;min-height:560px;display:grid;place-items:center;background:radial-gradient(ellipse 60% 70% at 50% 50%,rgba(40,80,140,.35),transparent 75%)}
.mid{text-align:center;max-width:560px;padding:0 24px;position:relative}
.mid .t{margin:0 auto}
.chip{position:absolute;background:var(--card);border:1px solid var(--line);border-radius:10px;padding:8px 14px;font-size:.85rem;color:var(--muted);box-shadow:0 10px 24px rgba(0,0,0,.35)}
@media(max-width:900px){.story{display:block;min-height:0}.chip{position:static;display:inline-block;margin:4px}.mid{margin-top:24px}}
</style>
