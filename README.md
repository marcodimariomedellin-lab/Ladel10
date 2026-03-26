# Ladel10
La mejor gastronomía Argentina en Medellín  
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>La Del 10 — Cocina Argentina</title>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Libre+Baskerville:ital,wght@0,400;0,700;1,400&family=Barlow:wght@300;400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --black:   #0a0a0a;
      --white:   #f5f2ec;
      --celeste: #74ACDF;
      --gold:    #F6B40E;
      --gray:    #1c1c1c;
      --midgray: #2e2e2e;
    }

    * { margin:0; padding:0; box-sizing:border-box; }
    html { scroll-behavior: smooth; }

    body {
      background: var(--black);
      color: var(--white);
      font-family: 'Barlow', sans-serif;
      font-weight: 300;
      overflow-x: hidden;
    }

    /* ══ HERO ══ */
    .hero {
      position: relative;
      height: 100svh;
      min-height: 500px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .hero-bg {
      position: absolute;
      inset: 0;
      background-image: url("https://res.cloudinary.com/dwamsxsqw/image/upload/v1774526090/PAGINAPRIMERA_vorhrv.jpg");
      background-size: cover;
      background-position: center 30%;
      filter: brightness(0.32) saturate(0.8);
      transform: scale(1.05);
      animation: slowzoom 18s ease-in-out infinite alternate;
    }

    @keyframes slowzoom {
      from { transform: scale(1.05); }
      to   { transform: scale(1.12); }
    }

    .hero-overlay {
      position: absolute; inset: 0;
      background: linear-gradient(to bottom,
        rgba(10,10,10,0.2) 0%,
        rgba(10,10,10,0) 40%,
        rgba(10,10,10,0.85) 100%);
    }

    .hero-stripe {
      position: absolute; top: 0; left: 0; right: 0; height: 5px;
      background: linear-gradient(90deg, var(--celeste), #fff, var(--celeste));
    }

    .hero-content {
      position: relative; z-index: 2;
      text-align: center; padding: 1.5rem;
    }

    .hero-logo {
      width: clamp(140px, 38vw, 240px);
      margin-bottom: 1.4rem;
      filter: drop-shadow(0 6px 28px rgba(0,0,0,0.75));
      opacity: 0;
      animation: fadeDown 1s ease forwards 0.3s;
    }

    .hero-tagline {
      font-family: 'Barlow', sans-serif;
      font-weight: 300;
      font-size: clamp(0.62rem, 2.2vw, 0.9rem);
      letter-spacing: 0.38em;
      text-transform: uppercase;
      color: var(--celeste);
      opacity: 0;
      animation: fadeDown 1s ease forwards 0.7s;
    }

    .hero-tagline span { color: rgba(245,242,236,0.28); margin: 0 0.6em; }

    .hero-scroll {
      position: absolute; bottom: 2rem; left: 50%; transform: translateX(-50%);
      z-index: 2; display: flex; flex-direction: column; align-items: center; gap: 0.4rem;
      opacity: 0; animation: fadeDown 1s ease forwards 1.2s;
    }

    .hero-scroll span {
      font-size: 0.6rem; letter-spacing: 0.3em; text-transform: uppercase;
      color: rgba(245,242,236,0.32);
    }

    .scroll-line {
      width: 1px; height: 36px;
      background: linear-gradient(to bottom, var(--celeste), transparent);
      animation: scrollpulse 2s ease-in-out infinite;
    }

    @keyframes scrollpulse {
      0%,100% { opacity:0.3; } 50% { opacity:1; }
    }

    /* ══ NAV ══ */
    nav {
      position: sticky; top: 0; z-index: 100;
      background: var(--gray);
      border-bottom: 2px solid var(--celeste);
      display: flex; justify-content: center; flex-wrap: wrap;
    }

    nav a {
      padding: 0.9rem 1.2rem;
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(0.85rem, 2.5vw, 1.05rem);
      letter-spacing: 0.18em;
      text-decoration: none;
      color: rgba(245,242,236,0.45);
      transition: color 0.25s;
      white-space: nowrap;
    }

    nav a:hover { color: var(--celeste); }

    /* ══ PHOTO BAND ══ */
    .photo-band {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr;
      height: 380px;
    }

    .photo-band-item { overflow: hidden; position: relative; }

    .photo-band-item img {
      width: 100%; height: 100%; object-fit: cover;
      transition: transform 0.6s ease, filter 0.6s ease;
      filter: brightness(0.72) saturate(0.85);
    }

    .photo-band-item:hover img {
      transform: scale(1.06); filter: brightness(0.95) saturate(1.1);
    }

    .photo-band-item .label {
      position: absolute; bottom: 0.8rem; left: 1rem;
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(1rem, 3vw, 1.4rem);
      letter-spacing: 0.1em; color: var(--white);
      text-shadow: 0 2px 12px rgba(0,0,0,0.85);
    }

    /* ══ DELIVERY BANNER ══ */
    .delivery-banner {
      background: var(--black);
      border-left: 4px solid var(--gold);
      border-top: 1px solid var(--midgray);
      border-bottom: 1px solid var(--midgray);
      padding: 1rem 1.5rem;
      display: flex; align-items: center; gap: 1rem;
      font-size: clamp(0.78rem, 2vw, 0.85rem);
      color: rgba(245,242,236,0.55);
    }

    .delivery-banner strong {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(1rem, 3vw, 1.15rem);
      letter-spacing: 0.12em; color: var(--gold);
    }

    /* ══ SECTION ══ */
    .section-wrap { max-width: 1100px; margin: 0 auto; padding: 4rem 1.2rem; }

    .section-title {
      display: flex; align-items: center; gap: 1rem; margin-bottom: 2.5rem;
    }

    .section-title h2 {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(2rem, 7vw, 4rem);
      letter-spacing: 0.08em; line-height: 1;
    }

    .title-line {
      flex: 1; height: 1px;
      background: linear-gradient(to right, var(--celeste), transparent);
    }

    .title-num {
      font-family: 'Libre Baskerville', serif;
      font-size: 0.8rem; font-style: italic; color: var(--celeste);
    }

    /* ══ EMPANADAS ══ */
    .empanadas-layout {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2px; background: var(--midgray); border: 2px solid var(--midgray);
    }

    .emp-photo { grid-row: 1 / 3; overflow: hidden; }

    .emp-photo img {
      width: 100%; height: 100%; object-fit: cover;
      transition: transform 0.5s ease;
    }

    .emp-photo:hover img { transform: scale(1.04); }

    .emp-intro { background: var(--midgray); padding: 1.8rem; }

    .emp-intro p {
      font-family: 'Libre Baskerville', serif;
      font-style: italic; font-size: 0.95rem; line-height: 1.7;
      color: rgba(245,242,236,0.65);
    }

    /* ── Price badge empanadas ── */
    .emp-price-badge {
      display: inline-flex; align-items: baseline; gap: 0.4rem;
      background: var(--celeste); color: var(--black);
      margin-top: 1.2rem; padding: 0.5rem 1.2rem; border-radius: 3px;
    }

    .emp-price-badge .amount {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 2.2rem; letter-spacing: 0.04em; line-height: 1;
    }

    .emp-price-badge .unit {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 1rem; letter-spacing: 0.15em; opacity: 0.65;
    }

    .emp-info { background: var(--gray); padding: 1.8rem; }

    .sabores-title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 1rem; letter-spacing: 0.18em;
      color: var(--celeste); margin-bottom: 1rem;
    }

    .sabores-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0.4rem 1rem; }

    .sabor-item {
      display: flex; align-items: center; gap: 0.4rem;
      font-family: 'Bebas Neue', sans-serif;
      font-size: 0.95rem; letter-spacing: 0.12em;
      color: rgba(245,242,236,0.82);
      padding: 0.25rem 0;
      border-bottom: 1px solid rgba(116,172,223,0.1);
    }

    .sabor-item::before { content: '·'; color: var(--celeste); font-size: 1.4rem; line-height: 0; }

    /* ══ QUOTE ══ */
    .quote-band {
      background: var(--celeste); padding: 3.5rem 1.5rem;
      text-align: center; position: relative; overflow: hidden;
    }

    .quote-band::before {
      content: '🇦🇷'; position: absolute; font-size: 10rem; opacity: 0.07;
      top: 50%; left: 50%; transform: translate(-50%,-50%);
    }

    .quote-band blockquote {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(1.8rem, 5vw, 3.2rem);
      letter-spacing: 0.1em; color: var(--black); position: relative;
    }

    .quote-band cite {
      display: block; margin-top: 0.6rem;
      font-family: 'Barlow', sans-serif; font-size: 0.72rem;
      font-style: normal; font-weight: 600;
      letter-spacing: 0.3em; text-transform: uppercase;
      color: rgba(10,10,10,0.45);
    }

    /* ══ SANDWICHES ══ */
    .sandwiches-grid {
      display: grid; grid-template-columns: repeat(3, 1fr);
      gap: 2px; background: var(--midgray);
    }

    .sandwich-card { background: var(--gray); overflow: hidden; }

    .sandwich-card .card-img {  
      width: 100%; height: 220px; object-fit: cover; display: block;
      transition: transform 0.5s ease, filter 0.5s ease;
      filter: brightness(0.78) saturate(0.85);
    }

    .sandwich-card:hover .card-img {
      transform: scale(1.05); filter: brightness(1) saturate(1.1);
    }

    .sandwich-card .card-body { padding: 1.2rem 1.4rem 1.6rem; }

    .card-name {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(1.3rem, 4vw, 1.7rem);
      letter-spacing: 0.08em; color: var(--white); margin-bottom: 0.4rem;
    }

    .card-desc {
      font-size: 0.8rem; line-height: 1.55;
      color: rgba(245,242,236,0.5); margin-bottom: 1rem;
    }

    /* ── Big price inside sandwich card ── */
    .card-price {
      display: flex; align-items: baseline; gap: 0.3rem;
      background: rgba(246,180,14,0.08);
      border-left: 3px solid var(--gold);
      padding: 0.5rem 0.8rem;
      margin-bottom: 0.7rem;
    }

    .card-price .price-num {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 2.2rem; letter-spacing: 0.04em;
      color: var(--gold); line-height: 1;
    }

    .card-price .price-label {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 0.85rem; letter-spacing: 0.18em;
      color: rgba(245,242,236,0.3);
    }

    .card-badge {
      display: inline-block;
      padding: 0.18rem 0.6rem;
      font-size: 0.58rem; font-weight: 600;
      letter-spacing: 0.18em; text-transform: uppercase;
      border: 1px solid var(--celeste); color: var(--celeste); border-radius: 2px;
    }

    /* ══ BEBIDAS ══ */
    .bebidas-list {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
      gap: 1px; background: var(--midgray); border: 1px solid var(--midgray);
    }

    .bebida-item {
      background: var(--gray); padding: 1.4rem 1.8rem;
      transition: background 0.2s; display: flex; align-items: center;
    }

    .bebida-item:hover { background: var(--midgray); }

    .bebida-name {
      font-family: 'Libre Baskerville', serif;
      font-style: italic; font-size: 0.95rem;
      color: rgba(245,242,236,0.85);
    }

    /* ══ NOSOTROS ══ */
    .nosotros-wrap {
      text-align: center; max-width: 680px; margin: 0 auto; padding: 4rem 1.2rem;
    }

    .nosotros-wrap p.body-text {
      font-family: 'Libre Baskerville', serif;
      font-style: italic; font-size: clamp(0.95rem, 2.5vw, 1.1rem);
      line-height: 1.9; color: rgba(245,242,236,0.62);
    }

    .nosotros-wrap p.sub {
      margin-top: 1.5rem; font-size: 0.75rem;
      letter-spacing: 0.22em; text-transform: uppercase; color: var(--celeste);
    }

    /* ══ CONTACTO ══ */
    .contacto-wrap {
      max-width: 1100px; margin: 0 auto; padding: 4rem 1.2rem;
    }

    .contacto-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2px;
      background: var(--midgray);
      border: 2px solid var(--midgray);
    }

    .contacto-map {
      background: var(--gray);
      position: relative;
      min-height: 400px;
      overflow: hidden;
    }

    .contacto-map iframe {
      width: 100%;
      height: 100%;
      border: none;
      filter: brightness(0.85) saturate(0.7) contrast(1.1);
    }

    .contacto-info {
      background: var(--gray);
      padding: 2.5rem;
      display: flex;
      flex-direction: column;
      gap: 2rem;
    }

    .contact-item {
      display: flex;
      flex-direction: column;
      gap: 0.8rem;
      padding-bottom: 1.5rem;
      border-bottom: 1px solid rgba(116,172,223,0.1);
    }

    .contact-item:last-child {
      border-bottom: none;
      padding-bottom: 0;
    }

    .contact-label {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 0.9rem;
      letter-spacing: 0.18em;
      color: var(--celeste);
      text-transform: uppercase;
    }

    .contact-value {
      font-family: 'Libre Baskerville', serif;
      font-style: italic;
      font-size: 1rem;
      line-height: 1.6;
      color: rgba(245,242,236,0.75);
    }

    .contact-btn {
      display: inline-flex;
      align-items: center;
      gap: 0.8rem;
      padding: 0.9rem 1.8rem;
      font-family: 'Bebas Neue', sans-serif;
      font-size: 1.1rem;
      letter-spacing: 0.15em;
      text-decoration: none;
      background: var(--celeste);
      color: var(--black);
      border-radius: 3px;
      transition: all 0.3s ease;
      align-self: flex-start;
    }

    .contact-btn:hover {
      background: #8bbae6;
      transform: translateY(-2px);
      box-shadow: 0 4px 16px rgba(116,172,223,0.3);
    }

    .contact-btn-instagram {
      background: linear-gradient(135deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
      color: white;
    }

    .contact-btn-instagram:hover {
      opacity: 0.9;
      transform: translateY(-2px);
    }

    .contact-btn svg {
      width: 20px;
      height: 20px;
    }

    /* ══ BOTÓN FLOTANTE WHATSAPP ══ */
    .whatsapp-float {
      position: fixed;
      bottom: 25px;
      right: 25px;
      z-index: 999;
      width: 60px;
      height: 60px;
      background: #25D366;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 20px rgba(37,211,102,0.4);
      cursor: pointer;
      transition: all 0.3s ease;
      animation: pulse 2s infinite;
    }

    .whatsapp-float:hover {
      transform: scale(1.1);
      box-shadow: 0 6px 28px rgba(37,211,102,0.6);
    }

    .whatsapp-float svg {
      width: 32px;
      height: 32px;
      fill: white;
    }

    @keyframes pulse {
      0% { box-shadow: 0 4px 20px rgba(37,211,102,0.4); }
      50% { box-shadow: 0 4px 28px rgba(37,211,102,0.7); }
      100% { box-shadow: 0 4px 20px rgba(37,211,102,0.4); }
    }

    /* ══ FOOTER ══ */
    footer {
      background: var(--gray);
      border-top: 2px solid var(--celeste);
      padding: 3rem 1.5rem 2.5rem;
      text-align: center;
    }

    footer img.footer-logo {
      width: 100px; margin-bottom: 1.2rem;
      filter: drop-shadow(0 2px 14px rgba(116,172,223,0.25));
    }

    .footer-info {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(0.85rem, 2.5vw, 1rem);
      letter-spacing: 0.18em;
      color: rgba(245,242,236,0.42);
      line-height: 2;
    }

    .footer-socials {
      display: flex;
      justify-content: center;
      gap: 1.5rem;
      margin-top: 1.5rem;
    }

    .footer-socials a {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.5rem 1rem;
      font-family: 'Bebas Neue', sans-serif;
      font-size: 0.9rem;
      letter-spacing: 0.15em;
      text-decoration: none;
      color: rgba(245,242,236,0.6);
      border: 1px solid rgba(116,172,223,0.2);
      border-radius: 3px;
      transition: all 0.3s ease;
    }

    .footer-socials a:hover {
      color: var(--celeste);
      border-color: var(--celeste);
      transform: translateY(-2px);
    }

    .footer-socials svg {
      width: 16px;
      height: 16px;
    }

    .footer-copy {
      margin-top: 1.5rem; font-size: 0.6rem;
      letter-spacing: 0.2em; text-transform: uppercase;
      color: rgba(245,242,236,0.16);
    }

    /* ══ ANIMATIONS ══ */
    @keyframes fadeDown {
      from { opacity:0; transform: translateY(-14px); }
      to   { opacity:1; transform: translateY(0); }
    }

    /* ══ MOBILE ══ */
    @media (max-width: 640px) {
      .photo-band { grid-template-columns: 1fr; height: auto; }
      .photo-band-item { height: 200px; }
      .empanadas-layout { grid-template-columns: 1fr; }
      .emp-photo { grid-row: auto; height: 260px; }
      .sandwiches-grid { grid-template-columns: 1fr; }
      .sandwich-card .card-img { height: 200px; }
      .bebidas-list { grid-template-columns: 1fr 1fr; }
      .delivery-banner { flex-direction: column; align-items: flex-start; gap: 0.3rem; }
      .contacto-grid { grid-template-columns: 1fr; }
      .contacto-map { min-height: 300px; }
      .whatsapp-float { width: 55px; height: 55px; bottom: 20px; right: 20px; }
      .whatsapp-float svg { width: 28px; height: 28px; }
      .footer-socials { flex-direction: column; align-items: center; }
    }

    @media (max-width: 380px) {
      .bebidas-list { grid-template-columns: 1fr; }
      .sabores-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

<!-- HERO -->
<header class="hero">
  <div class="hero-stripe"></div>
  <div class="hero-bg"></div>
  <div class="hero-overlay"></div>
  <div class="hero-content">
    <img class="hero-logo" src="https://res.cloudinary.com/dwamsxsqw/image/upload/v1774526081/logoprincipal_w4w5lg.png" alt="La Del 10 — Cocina Argentina" style="width: 70%;">
    <p class="hero-tagline">Cocina Argentina <span>·</span> Sabores Auténticos <span>·</span> Medellín</p>
  </div>
  <div class="hero-scroll">
  </div>
</header>

<!-- NAV -->
<nav>
  <a href="#empanadas">Empanadas</a>
  <a href="#sandwiches">Sándwiches</a>
  <a href="#bebidas">Bebidas</a>
  <a href="#nosotros">Nosotros</a>
  <a href="#contacto">Contacto</a>
</nav>

<!-- PHOTO BAND -->
<div class="photo-band">
  <div class="photo-band-item">
    <img src="https://res.cloudinary.com/dwamsxsqw/image/upload/v1774526283/de10_aa2xog.jpg" alt="...">
    <span class="label">La Del 10</span>
  </div>
  <div class="photo-band-item">
    <img src="https://res.cloudinary.com/dwamsxsqw/image/upload/v1774526357/empanadas_iyif27.jpg" alt="...">
    <span class="label">Empanadas</span>
  </div>
  <div class="photo-band-item">
    <img class="card-img" src="https://res.cloudinary.com/dwamsxsqw/image/upload/v1774526088/Milanesa_tpw7ai.jpg" alt="...">
    <span class="label">Milanesa</span>
  </div>
</div>

<!-- DELIVERY BANNER -->
<div class="delivery-banner">
  <strong>DOMICILIOS</strong>
  <span>Pedí desde casa · Belén San Bernardo · Medellín</span>
</div>

<!-- 01 EMPANADAS -->
<section id="empanadas">
  <div class="section-wrap">
    <div class="section-title">
      <span class="title-num">01</span>
      <h2>Empanadas</h2>
      <div class="title-line"></div>
    </div>
    <div class="empanadas-layout">
      <div class="emp-photo">
        <img src="https://res.cloudinary.com/dwamsxsqw/image/upload/v1774526079/foto_plato_real_d9k2xf.jpg">
      </div>
      <div class="emp-intro">
        <p>Receta auténtica argentina, masa artesanal, recién horneadas. Acompañadas de chimichurri casero y salsa de ajo cremosa.</p>
        <div class="emp-price-badge">
          <span class="amount">7.000</span>
          <span class="unit">COP / c/u</span>
        </div>
      </div>
      <div class="emp-info">
        <p class="sabores-title">Sabores disponibles</p>
        <div class="sabores-grid">
          <div class="sabor-item">Carne criolla</div>
          <div class="sabor-item">Carne</div>
          <div class="sabor-item">Pollo</div>
          <div class="sabor-item">Atún</div>
          <div class="sabor-item">Jamón y queso</div>
          <div class="sabor-item">Maíz y queso</div>
          <div class="sabor-item">Caprece</div>
          <div class="sabor-item">Hawaiana</div>
          <div class="sabor-item">Ranchera</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- QUOTE -->
<div class="quote-band">
  <blockquote>El sabor de Argentina llega a Medellín</blockquote>
  <cite>— La Del 10 · Cocina Argentina</cite>
</div>

<!-- 02 SÁNDWICHES -->
<section id="sandwiches">
  <div class="section-wrap">
    <div class="section-title">
      <span class="title-num">02</span>
      <h2>Sándwiches</h2>
      <div class="title-line"></div>
    </div>
    <div class="sandwiches-grid">

      <div class="sandwich-card">
        <img class="card-img" src="https://res.cloudinary.com/dwamsxsqw/image/upload/v1774526088/Milanesa_tpw7ai.jpg" alt="...">
        <div class="card-body">
          <p class="card-name">Sándwich de Milanesa</p>
          <p class="card-desc">Milanesa clásica en pan artesanal, con lechuga, tomate y salsa. El ícono de la cocina porteña.</p>
          <div class="card-price">
            <span class="price-num">30.000</span>
            <span class="price-label">COP</span>
          </div>
          <span class="card-badge">Estrella de la casa</span>
        </div>
      </div>

      <div class="sandwich-card">
        <img class="card-img" src="https://res.cloudinary.com/dwamsxsqw/image/upload/v1774526086/chorisolo_o4dnqp.jpg" alt="...">
        <div class="card-body">
          <p class="card-name">Choripán</p>
          <p class="card-desc">Chorizo criollo en pan crujiente con chimichurri casero. El clásico argentino de siempre.</p>
          <div class="card-price">
            <span class="price-num">17.000</span>
            <span class="price-label">COP</span>
          </div>
          <span class="card-badge">Tradicional</span>
        </div>
      </div>

      <div class="sandwich-card">
        <img class="card-img" src="https://res.cloudinary.com/dwamsxsqw/image/upload/v1774526088/Hamburguesa_tjqh0w.jpg" alt="...">
        <div class="card-body">
          <p class="card-name">Hamburguesa</p>
          <p class="card-desc">Medallón de carne, queso cheddar, lechuga, tomate y aderezo especial de la casa.</p>
          <div class="card-price">
            <span class="price-num">20.000</span>
            <span class="price-label">COP</span>
          </div>
          <span class="card-badge">Favorita</span>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- 03 BEBIDAS -->
<section id="bebidas">
  <div class="section-wrap">
    <div class="section-title">
      <span class="title-num">03</span>
      <h2>Bebidas</h2>
      <div class="title-line"></div>
    </div>
    <div class="bebidas-list">
      <div class="bebida-item"><span class="bebida-name">Coca-Cola</span></div>
      <div class="bebida-item"><span class="bebida-name">Coca-Cola Zero</span></div>
      <div class="bebida-item"><span class="bebida-name">Quatro</span></div>
      <div class="bebida-item"><span class="bebida-name">Cervezas</span></div>
    </div>
  </div>
</section>

<!-- 04 NOSOTROS -->
<section id="nosotros">
  <div class="nosotros-wrap">
    <div class="section-title" style="justify-content:center;">
      <span class="title-num">04</span>
      <h2>Nosotros</h2>
      <div class="title-line"></div>
    </div>
    <p class="body-text">
      Somos argentinos en Medellín con una sola misión: traerte el sabor auténtico de casa. Cada empanada horneada, cada choripán a la parrilla, cada milanesa apanada a mano lleva el cariño y la tradición de nuestra cocina.
    </p>
    <p class="sub">Belén San Bernardo · Medellín · Domicilios disponibles</p>
  </div>
</section>

<!-- 05 CONTACTO -->
<section id="contacto">
  <div class="contacto-wrap">
    <div class="section-title">
      <span class="title-num">05</span>
      <h2>Contacto</h2>
      <div class="title-line"></div>
    </div>
    <div class="contacto-grid">
      <div class="contacto-info">
        <div class="contact-item">
          <span class="contact-label">Ubicación</span>
          <p class="contact-value">Calle 20 #75a-19, Medellín, Belén, Medellín, Antioquiabr>Belén San Bernardo<br>Medellín, Antioquia</p>
          <a href="https://maps.app.goo.gl/UQ2ByZLTEoWNRXGdA" target="_blank" class="contact-btn">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
            </svg>
            Ver en Maps
          </a>
        </div>

        <div class="contact-item">
          <span class="contact-label">WhatsApp</span>
          <p class="contact-value">+57 324 533 8056</p>
          <a href="https://wa.me/573245338056?text=Hola!%20Quiero%20hacer%20un%20pedido" target="_blank" class="contact-btn">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
              <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
            </svg>
            Escribinos
          </a>
        </div>

        <div class="contact-item">
          <span class="contact-label">Instagram</span>
          <p class="contact-value">@ladel10arg</p>
          <a href="https://www.instagram.com/ladel10arg?igsh=MXNkbmRnMmNsN25pMw==" target="_blank" class="contact-btn contact-btn-instagram">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
            </svg>
            Seguinos
          </a>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- BOTÓN FLOTANTE WHATSAPP -->
<a href="https://wa.me/573245338056?text=Hola!%20Quiero%20hacer%20un%20pedido" target="_blank" class="whatsapp-float" aria-label="Contactar por WhatsApp">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
    <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
  </svg>
</a>

<!-- FOOTER -->
<footer>
  <img class="footer-logo" src="https://res.cloudinary.com/dwamsxsqw/image/upload/v1774526080/Chatlogo._rsbdrr.png" alt="La Del 10">
  <div class="footer-info">
    <p>Belén San Bernardo · Medellín</p>
    <p>Domicilios disponibles</p>
  </div>
  
  <div class="footer-socials">
    <a href="https://wa.me/573245338056?text=Hola!%20Quiero%20hacer%20un%20pedido" target="_blank">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
        <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
      </svg>
      WhatsApp
    </a>
    <a href="https://www.instagram.com/ladel10arg?igsh=MXNkbmRnMmNsN25pMw==" target="_blank">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
        <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
      </svg>
      Instagram
    </a>
  </div>
  
  <p class="footer-copy">© Marco Di Mario · Medellín 2026</p>
</footer>

</body>
</html>
