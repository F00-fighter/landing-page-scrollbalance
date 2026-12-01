<template>
  <header class="nav">
    <div class="wrap row">
      <a href="#top" class="logo" aria-label="ScrollBalance">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#63a8f2" stroke-width="2" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg>
        ScrollBalance
      </a>
      <nav class="links" aria-label="Navigasi utama">
        <a href="#cara-kerja">Cara kerja</a>
        <a href="#fitur">Fitur</a>
        <a href="#kendali">Kendali</a>
      </nav>
      <a href="#waitlist" class="btn btn-primary sm">Gabung waitlist</a>
    </div>
  </header>
</template>
<style scoped>
.nav{position:sticky;top:0;z-index:10;background:rgba(15,26,46,.88);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
.row{display:flex;align-items:center;justify-content:space-between;height:64px;gap:16px}
.logo{display:flex;align-items:center;gap:8px;font-weight:700;text-decoration:none}
.links{display:flex;gap:28px;color:var(--muted);font-size:.95rem}
.links a{text-decoration:none}.links a:hover{color:var(--text)}
.sm{padding:9px 18px;font-size:.9rem}
@media(max-width:700px){.links{display:none}}
</style>
