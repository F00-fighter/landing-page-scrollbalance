<template>
  <footer class="f">
    <div class="wrap g">
      <div><b class="b">ScrollBalance</b><p>Proyek mata kuliah Pengelolaan Produk Digital, Fakultas Ilmu Komputer, Universitas Indonesia, Gasal 2026/2027.</p></div>
      <div><h3>Produk</h3><a href="#cara-kerja">Cara kerja</a><a href="#fitur">Fitur</a><a href="#waitlist">Waitlist</a></div>
      <div><h3>Kelompok A03</h3><span>Farrel Dharmawan Dwiyudanto</span><span>Eva Yunia Aliyanshah</span><span>Mahesa Farih Prasetyo</span><span>Haekal Alexander Dinova</span></div>
    </div>
  </footer>
</template>
<style scoped>
.f{background:#050a12;padding:48px 0;color:var(--muted);font-size:.85rem}
.g{display:grid;grid-template-columns:1.4fr 1fr 1.2fr;gap:40px}
.g div{display:grid;gap:6px;align-content:start}
.b{color:var(--text);font-size:1.1rem}.f h3{color:var(--text);font-size:.9rem}.f a{text-decoration:none}.f a:hover{color:var(--text)}
@media(max-width:700px){.g{grid-template-columns:1fr}}
</style>
