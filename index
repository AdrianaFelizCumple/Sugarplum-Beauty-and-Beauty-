<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Sugar Plum: maquillaje y cuidado personal auténtico, cuidadosamente seleccionado.">
  <title>Sugar Plum — Beauty & Personal Care</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400;1,500&display=swap" rel="stylesheet">

  <style>
    :root {
      --paper: #fffdfc;
      --white: #ffffff;
      --ink: #292421;
      --muted: #827a76;
      --blush: #f4e8e7;
      --rose: #bd8588;
      --line: #eee7e4;
      --serif: "Playfair Display", Georgia, serif;
      --sans: "DM Sans", Arial, sans-serif;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      color: var(--ink);
      background: var(--paper);
      font-family: var(--sans);
      line-height: 1.65;
    }
    img { display: block; width: 100%; object-fit: cover; }
    a { color: inherit; text-decoration: none; }
    button { font: inherit; }
    .wrap { width: min(1180px, calc(100% - 48px)); margin: 0 auto; }

    .announcement {
      padding: 9px 16px;
      text-align: center;
      background: var(--blush);
      color: #695b58;
      font-size: 11px;
      letter-spacing: .12em;
      text-transform: uppercase;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: rgba(255,253,252,.96);
      border-bottom: 1px solid var(--line);
      backdrop-filter: blur(12px);
    }
    .nav {
      min-height: 76px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 30px;
    }
    .brand {
      display: inline-flex;
      flex-direction: column;
      line-height: 1;
      flex-shrink: 0;
    }
    .brand-name {
      font: italic 30px var(--serif);
      color: var(--rose);
      letter-spacing: -.04em;
    }
    .brand-caption {
      margin-top: 6px;
      font-size: 8px;
      letter-spacing: .2em;
      text-transform: uppercase;
      color: var(--muted);
    }
    .nav-links {
      display: flex;
      align-items: center;
      justify-content: flex-end;
      gap: clamp(13px, 2.2vw, 30px);
      color: #69635f;
      font-size: 12px;
    }
    .nav-links a { transition: color .2s ease; }
    .nav-links a:hover { color: var(--rose); }
    .menu-toggle {
      display: none;
      border: 0;
      background: transparent;
      color: var(--ink);
      font-size: 24px;
      cursor: pointer;
    }

    .hero {
      min-height: 620px;
      display: grid;
      grid-template-columns: 1fr 1.08fr;
      background: #f8f2f0;
    }
    .hero-copy {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      justify-content: center;
      padding: 80px max(44px, calc((100vw - 1180px) / 2));
      padding-right: 50px;
    }
    .eyebrow {
      margin: 0 0 18px;
      color: var(--rose);
      font-size: 10px;
      letter-spacing: .22em;
      text-transform: uppercase;
    }
    h1, h2, h3, p { margin-top: 0; }
    h1, h2, h3 { font-family: var(--serif); font-weight: 400; }
    h1 {
      max-width: 520px;
      margin-bottom: 20px;
      font-size: clamp(44px, 6vw, 76px);
      line-height: 1.08;
      letter-spacing: -.04em;
    }
    h1 em, h2 em { color: var(--rose); font-weight: 400; }
    .hero-copy > p:not(.eyebrow) {
      max-width: 410px;
      color: #6f6762;
      font-size: 14px;
    }
    .button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-height: 48px;
      padding: 0 24px;
      margin-top: 20px;
      border: 1px solid var(--ink);
      background: var(--ink);
      color: white;
      font-size: 10px;
      letter-spacing: .14em;
      text-transform: uppercase;
      transition: background .2s ease, color .2s ease, transform .2s ease;
    }
    .button:hover { background: transparent; color: var(--ink); transform: translateY(-2px); }
    .button-light { border-color: var(--rose); background: var(--rose); }
    .button-light:hover { color: var(--rose); }
    .hero-image {
      min-height: 620px;
      background:
        linear-gradient(0deg, rgba(42,31,29,.08), transparent 35%),
        url("https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&w=1400&q=85") center 42% / cover;
    }

    section { padding: 100px 0; }
    .section-heading {
      max-width: 650px;
      margin: 0 auto 46px;
      text-align: center;
    }
    .section-heading h2 {
      margin-bottom: 12px;
      font-size: clamp(34px, 4vw, 48px);
      line-height: 1.15;
    }
    .section-heading p { margin-bottom: 0; color: var(--muted); font-size: 13px; }

    .intro {
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      gap: 9%;
    }
    .intro-image { height: 480px; }
    .intro-copy { max-width: 470px; }
    .intro-copy h2 { margin-bottom: 20px; font-size: clamp(36px, 4vw, 52px); line-height: 1.15; }
    .intro-copy p { color: var(--muted); font-size: 14px; }
    .signature { margin-top: 25px; color: var(--rose); font: italic 24px var(--serif); }

    .categories { background: #faf6f4; }
    .category-grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 16px;
    }
    .category-card { position: relative; overflow: hidden; min-height: 310px; }
    .category-card img { height: 310px; transition: transform .6s ease; }
    .category-card:hover img { transform: scale(1.05); }
    .category-card::after {
      position: absolute;
      inset: 45% 0 0;
      content: "";
      background: linear-gradient(transparent, rgba(26,20,19,.58));
    }
    .category-card span {
      position: absolute;
      z-index: 1;
      bottom: 20px;
      left: 18px;
      color: white;
      font: 22px var(--serif);
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 22px;
    }
    .product-image { position: relative; overflow: hidden; background: #f5eeeb; }
    .product-image img { aspect-ratio: 4 / 4.7; transition: transform .5s ease; }
    .product-card:hover .product-image img { transform: scale(1.04); }
    .tag {
      position: absolute;
      top: 12px;
      left: 12px;
      padding: 5px 9px;
      background: var(--paper);
      color: var(--rose);
      font-size: 9px;
      letter-spacing: .12em;
      text-transform: uppercase;
    }
    .product-info { padding: 15px 2px 0; }
    .product-info h3 { margin-bottom: 4px; font-size: 20px; }
    .product-info p { margin-bottom: 8px; color: var(--muted); font-size: 11px; }
    .price { color: var(--rose); font-size: 12px; }

    .new-arrivals {
      padding: 0;
      display: grid;
      grid-template-columns: 1fr 1fr;
      background: var(--blush);
    }
    .new-arrivals-image {
      min-height: 480px;
      background: url("https://images.unsplash.com/photo-1596462502278-27bfdc403348?auto=format&fit=crop&w=1200&q=85") center / cover;
    }
    .new-arrivals-copy {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      justify-content: center;
      padding: 70px 12%;
    }
    .new-arrivals-copy h2 { margin-bottom: 16px; font-size: clamp(38px, 5vw, 58px); line-height: 1.1; }
    .new-arrivals-copy p { max-width: 390px; color: #71635f; font-size: 13px; }

    .brands { padding: 62px 0; border-top: 1px solid var(--line); border-bottom: 1px solid var(--line); }
    .brands-title { margin-bottom: 28px; text-align: center; color: var(--muted); font-size: 9px; letter-spacing: .2em; text-transform: uppercase; }
    .brand-list {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: clamp(25px, 6vw, 80px);
      color: #827773;
      font: italic 23px var(--serif);
    }

    .values { background: #faf6f4; }
    .value-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 28px; }
    .value-card { padding: 24px 18px; border-top: 1px solid #d9c7c3; }
    .value-number { color: var(--rose); font: italic 18px var(--serif); }
    .value-card h3 { margin: 12px 0 8px; font-size: 22px; }
    .value-card p { margin: 0; color: var(--muted); font-size: 12px; }

    .shopping-grid { display: grid; grid-template-columns: .8fr 1.2fr; gap: 10%; }
    .shopping-grid h2 { font-size: 43px; line-height: 1.15; }
    .shopping-grid > div > p { color: var(--muted); font-size: 13px; }
    .steps { border-top: 1px solid var(--line); }
    .step {
      display: grid;
      grid-template-columns: 44px 1fr;
      gap: 10px;
      padding: 18px 0;
      border-bottom: 1px solid var(--line);
    }
    .step-number { color: var(--rose); font: italic 18px var(--serif); }
    .step h3 { margin: 0 0 4px; font-size: 19px; }
    .step p { margin: 0; color: var(--muted); font-size: 12px; }

    .faq { background: #faf6f4; }
    .faq-list { max-width: 790px; margin: auto; }
    details { border-bottom: 1px solid #e6dcd8; }
    summary {
      position: relative;
      padding: 20px 36px 20px 0;
      cursor: pointer;
      list-style: none;
      font: 20px var(--serif);
    }
    summary::-webkit-details-marker { display: none; }
    summary::after { position: absolute; right: 4px; content: "+"; color: var(--rose); font: 22px var(--sans); }
    details[open] summary::after { content: "−"; }
    details p { max-width: 690px; padding: 0 35px 18px 0; margin: 0; color: var(--muted); font-size: 13px; }

    .contact {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8%;
      align-items: center;
    }
    .contact h2 { margin-bottom: 15px; font-size: clamp(38px, 5vw, 58px); line-height: 1.1; }
    .contact p { color: var(--muted); font-size: 13px; }
    .contact-box { padding: 38px; border: 1px solid var(--line); background: white; }
    .contact-box p { margin-bottom: 10px; }
    .contact-box a { color: var(--rose); }
    .socials { display: flex; gap: 20px; margin-top: 24px; font-size: 11px; letter-spacing: .08em; text-transform: uppercase; }
    .socials a:hover { color: var(--rose); }

    footer { padding: 42px 0 25px; border-top: 1px solid var(--line); }
    .footer-top { display: flex; align-items: flex-start; justify-content: space-between; gap: 30px; }
    .footer-nav { display: flex; flex-wrap: wrap; gap: 18px; color: var(--muted); font-size: 11px; }
    .copyright { margin: 30px 0 0; padding-top: 18px; border-top: 1px solid var(--line); color: var(--muted); font-size: 10px; }

    @media (max-width: 900px) {
      .nav-links { gap: 12px; font-size: 10px; }
      .category-grid { grid-template-columns: repeat(3, 1fr); }
      .category-card:nth-child(n+4) { display: none; }
      .product-grid { grid-template-columns: repeat(2, 1fr); }
      .value-grid { grid-template-columns: repeat(2, 1fr); }
      .hero-copy { padding-left: 32px; }
    }
    @media (max-width: 650px) {
      .wrap { width: min(100% - 36px, 520px); }
      .nav { min-height: 66px; }
      .menu-toggle { display: block; }
      .nav-links {
        display: none;
        position: absolute;
        top: 66px;
        left: 0;
        right: 0;
        padding: 20px 24px;
        flex-direction: column;
        align-items: flex-start;
        background: var(--paper);
        border-bottom: 1px solid var(--line);
      }
      .nav-links.open { display: flex; }
      .nav-links a { font-size: 13px; }
      .hero { grid-template-columns: 1fr; }
      .hero-copy { padding: 70px 28px; }
      .hero-image { min-height: 390px; }
      section { padding: 72px 0; }
      .intro, .shopping-grid, .contact { grid-template-columns: 1fr; gap: 34px; }
      .intro-image { height: 350px; }
      .category-grid { grid-template-columns: repeat(2, 1fr); gap: 10px; }
      .category-card, .category-card img { min-height: 230px; height: 230px; }
      .category-card:nth-child(4) { display: block; }
      .category-card span { left: 12px; bottom: 12px; font-size: 18px; }
      .product-grid { gap: 20px 12px; }
      .product-info h3 { font-size: 17px; }
      .new-arrivals { grid-template-columns: 1fr; }
      .new-arrivals-image { min-height: 330px; }
      .new-arrivals-copy { padding: 50px 28px; }
      .value-grid { gap: 12px; }
      .value-card { padding: 18px 10px; }
      .value-card h3 { font-size: 19px; }
      .contact-box { padding: 25px; }
      .footer-top { flex-direction: column; }
      .footer-nav { gap: 12px; }
    }
  </style>
</head>

<body>
  <!-- Edita este mensaje promocional aquí -->
  <div class="announcement">Belleza auténtica, seleccionada con cariño · Consultas por mensaje</div>

  <header>
    <div class="wrap nav">
      <a class="brand" href="#inicio" aria-label="Sugar Plum, inicio">
        <span class="brand-name">Sugar Plum</span>
        <span class="brand-caption">Beauty & Personal Care</span>
      </a>

      <button class="menu-toggle" aria-label="Abrir menú" aria-expanded="false">☰</button>
      <nav class="nav-links" aria-label="Navegación principal">
        <a href="#inicio">Inicio</a>
        <a href="#labios">Labios</a>
        <a href="#mejillas">Mejillas</a>
        <a href="#skin-care">Skin Care</a>
        <a href="#body-care">Body Care</a>
        <a href="#aplicadores">Aplicadores</a>
        <a href="#envios">Envíos y pagos</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" id="inicio">
      <div class="hero-copy">
        <p class="eyebrow">Una selección para sentirte tú</p>
        <h1>Tu ritual de belleza, <em>un pequeño lujo.</em></h1>
        <p>Maquillaje y cuidado personal elegidos con amor para acompañar cada una de tus versiones.</p>
        <a class="button" href="#colecciones">Explorar colecciones</a>
      </div>
      <div class="hero-image" role="img" aria-label="Editorial de maquillaje y belleza"></div>
    </section>

    <section>
      <div class="wrap intro">
        <img class="intro-image"
             src="https://images.unsplash.com/photo-1596462502278-27bfdc403348?auto=format&fit=crop&w=1000&q=85"
             alt="Selección de productos de belleza">
        <div class="intro-copy">
          <p class="eyebrow">Conoce Sugar Plum</p>
          <h2>Belleza elegida con <em>intención.</em></h2>
          <p>En Sugar Plum creemos que los pequeños rituales pueden hacer especial cualquier día. Ofrecemos productos 100% auténticos de maquillaje y cuidado personal, cuidadosamente seleccionados y traídos desde Estados Unidos.</p>
          <p>Queremos ayudarte a descubrir esos favoritos que se sienten hechos para ti, con una atención cercana y una selección que evoluciona contigo.</p>
          <div class="signature">Con cariño, Sugar Plum</div>
        </div>
      </div>
    </section>

    <section class="categories" id="colecciones">
      <div class="wrap">
        <div class="section-heading">
          <p class="eyebrow">Encuentra tus favoritos</p>
          <h2>Explora por <em>categoría</em></h2>
          <p>Un universo de belleza para cada momento y cada ritual.</p>
        </div>

        <!-- Cambia las fotografías y los enlaces de cada categoría aquí -->
        <div class="category-grid">
          <a class="category-card" id="labios" href="#productos">
            <img src="https://images.unsplash.com/photo-1586495777744-4413f21062fa?auto=format&fit=crop&w=700&q=80" alt="Maquillaje para labios">
            <span>Labios</span>
          </a>
          <a class="category-card" id="mejillas" href="#productos">
            <img src="https://images.unsplash.com/photo-1526045478516-99145907023c?auto=format&fit=crop&w=700&q=80" alt="Productos de maquillaje para mejillas">
            <span>Mejillas</span>
          </a>
          <a class="category-card" id="skin-care" href="#productos">
            <img src="https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?auto=format&fit=crop&w=700&q=80" alt="Productos de cuidado facial">
            <span>Skin Care</span>
          </a>
          <a class="category-card" id="body-care" href="#productos">
            <img src="https://images.unsplash.com/photo-1608571423902-eed4a5ad8108?auto=format&fit=crop&w=700&q=80" alt="Productos de cuidado corporal">
            <span>Body Care</span>
          </a>
          <a class="category-card" id="aplicadores" href="#productos">
            <img src="https://images.unsplash.com/photo-1512496015851-a90fb38ba796?auto=format&fit=crop&w=700&q=80" alt="Brochas y aplicadores de maquillaje">
            <span>Aplicadores</span>
          </a>
        </div>
      </div>
    </section>

    <section id="productos">
      <div class="wrap">
        <div class="section-heading">
          <p class="eyebrow">Una selección especial</p>
          <h2>Favoritos de <em>Sugar Plum</em></h2>
          <p>Consulta disponibilidad y detalles de tus productos favoritos por mensaje.</p>
        </div>

        <!-- Productos de ejemplo: edita fotos, nombres, descripciones y precios -->
        <div class="product-grid">
          <article class="product-card">
            <div class="product-image">
              <span class="tag">Favorito</span>
              <img src="https://images.unsplash.com/photo-1586495777744-4413f21062fa?auto=format&fit=crop&w=700&q=80" alt="Labial en tono rosa">
            </div>
            <div class="product-info">
              <h3>Labial Soft Rose</h3>
              <p>Color suave para llevar todos los días.</p>
              <span class="price">$18.00 · Precio de ejemplo</span>
            </div>
          </article>
          <article class="product-card">
            <div class="product-image">
              <span class="tag">Nuevo</span>
              <img src="https://images.unsplash.com/photo-1596704017254-9b121068fb31?auto=format&fit=crop&w=700&q=80" alt="Paleta de maquillaje">
            </div>
            <div class="product-info">
              <h3>Paleta Daydream</h3>
              <p>Tonos versátiles para crear tu propio estilo.</p>
              <span class="price">$24.00 · Precio de ejemplo</span>
            </div>
          </article>
          <article class="product-card">
            <div class="product-image">
              <img src="https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?auto=format&fit=crop&w=700&q=80" alt="Cuidado para la piel">
            </div>
            <div class="product-info">
              <h3>Ritual de hidratación</h3>
              <p>Un detalle amable para tu rutina de cuidado.</p>
              <span class="price">$21.00 · Precio de ejemplo</span>
            </div>
          </article>
          <article class="product-card">
            <div class="product-image">
              <span class="tag">Selección SP</span>
              <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&w=700&q=80" alt="Colección de maquillaje">
            </div>
            <div class="product-info">
              <h3>Glow Blush</h3>
              <p>Un toque de color fresco y luminoso.</p>
              <span class="price">$16.00 · Precio de ejemplo</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="new-arrivals">
      <div class="new-arrivals-image" role="img" aria-label="Nuevos productos de belleza"></div>
      <div class="new-arrivals-copy">
        <p class="eyebrow">Recién llegados</p>
        <h2>Un nuevo <em>descubrimiento</em> te espera.</h2>
        <p>Estamos renovando nuestra selección con nuevos hallazgos de maquillaje y cuidado personal. Escríbenos para conocer las novedades y confirmar disponibilidad.</p>
        <a class="button button-light" href="#contacto">Preguntar por novedades</a>
      </div>
    </section>

    <section class="brands">
      <div class="wrap">
        <p class="brands-title">Algunas marcas que puedes encontrar</p>
        <!-- Reemplaza o agrega marcas según tu inventario -->
        <div class="brand-list">
          <span>e.l.f.</span>
          <span>NYX</span>
          <span>Milani</span>
          <span>ColourPop</span>
          <span>Maybelline</span>
        </div>
      </div>
    </section>

    <section class="values">
      <div class="wrap">
        <div class="section-heading">
          <p class="eyebrow">La diferencia Sugar Plum</p>
          <h2>Detalles que hacen la <em>diferencia</em></h2>
        </div>
        <div class="value-grid">
          <article class="value-card">
            <span class="value-number">01</span>
            <h3>Autenticidad</h3>
            <p>Ofrecemos productos auténticos y ponemos especial atención en su selección.</p>
          </article>
          <article class="value-card">
            <span class="value-number">02</span>
            <h3>Selección cuidada</h3>
            <p>Cada producto se elige pensando en calidad, estilo y uso cotidiano.</p>
          </article>
          <article class="value-card">
            <span class="value-number">03</span>
            <h3>Desde Estados Unidos</h3>
            <p>Traemos productos seleccionados para acercarte nuevas opciones de belleza.</p>
          </article>
          <article class="value-card">
            <span class="value-number">04</span>
            <h3>Atención cercana</h3>
            <p>Estamos aquí para responder tus preguntas y ayudarte a elegir.</p>
          </article>
        </div>
      </div>
    </section>

    <section id="envios">
      <div class="wrap shopping-grid">
        <div>
          <p class="eyebrow">Información de compra</p>
          <h2>Comprar es tan fácil como <em>escribirnos.</em></h2>
          <p>La disponibilidad puede variar. Contáctanos para confirmar existencias, precios vigentes, opciones de pago y detalles de entrega.</p>
          <a class="button" href="#contacto">Consultar por mensaje</a>
        </div>
        <div class="steps">
          <article class="step">
            <span class="step-number">01</span>
            <div><h3>Elige tu favorito</h3><p>Explora las categorías y guarda el nombre del producto que te interesa.</p></div>
          </article>
          <article class="step">
            <span class="step-number">02</span>
            <div><h3>Consulta disponibilidad</h3><p>Escríbenos para confirmar existencias, precio y detalles del producto.</p></div>
          </article>
          <article class="step">
            <span class="step-number">03</span>
            <div><h3>Coordina tu compra</h3><p>Te compartiremos los métodos de pago disponibles y cómo recibir tu pedido.</p></div>
          </article>
          <article class="step">
            <span class="step-number">04</span>
            <div><h3>Recibe tu pedido</h3><p>Los tiempos, costos y zonas de entrega se confirman al coordinar la compra.</p></div>
          </article>
        </div>
      </div>
    </section>

    <section class="faq">
      <div class="wrap">
        <div class="section-heading">
          <p class="eyebrow">Estamos para ayudarte</p>
          <h2>Preguntas <em>frecuentes</em></h2>
        </div>
        <!-- Edita las preguntas y respuestas para reflejar tus políticas reales -->
        <div class="faq-list">
          <details>
            <summary>¿Los productos son auténticos?</summary>
            <p>Sí. En Sugar Plum ofrecemos productos auténticos, cuidadosamente seleccionados. Si tienes preguntas sobre un producto específico, escríbenos.</p>
          </details>
          <details>
            <summary>¿Cómo puedo saber si un producto está disponible?</summary>
            <p>La disponibilidad puede cambiar. Contáctanos con el nombre del producto y te confirmaremos si está disponible.</p>
          </details>
          <details>
            <summary>¿Qué métodos de pago aceptan?</summary>
            <p>Los métodos de pago disponibles se confirman por mensaje al momento de coordinar tu compra.</p>
          </details>
          <details>
            <summary>¿Hacen entregas?</summary>
            <p>Escríbenos para consultar las zonas, tiempos y costos de entrega vigentes.</p>
          </details>
          <details>
            <summary>¿Cómo realizo una compra?</summary>
            <p>Envíanos un mensaje con el producto que te interesa. Te ayudaremos con disponibilidad, precio y los siguientes pasos.</p>
          </details>
        </div>
      </div>
    </section>

    <section id="contacto">
      <div class="wrap contact">
        <div>
          <p class="eyebrow">Nos encantará leerte</p>
          <h2>Tu próximo favorito está a un <em>mensaje.</em></h2>
          <p>¿Buscas algo especial o tienes dudas? Escríbenos y te ayudaremos con mucho gusto.</p>
          <a class="button" href="mailto:hola@sugarplum.com">Escribir por correo</a>
        </div>
        <div class="contact-box">
          <p><strong>Correo</strong><br><a href="mailto:hola@sugarplum.com">hola@sugarplum.com</a></p>
          <p><strong>Instagram</strong><br><a href="https://instagram.com/" target="_blank" rel="noopener">@sugarplum</a></p>
          <p><strong>Atención</strong><br>Consultas por mensaje directo</p>
          <div class="socials">
            <a href="https://instagram.com/" target="_blank" rel="noopener">Instagram ↗</a>
            <a href="https://facebook.com/" target="_blank" rel="noopener">Facebook ↗</a>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap">
      <div class="footer-top">
        <a class="brand" href="#inicio">
          <span class="brand-name">Sugar Plum</span>
          <span class="brand-caption">Beauty & Personal Care</span>
        </a>
        <nav class="footer-nav" aria-label="Enlaces del pie de página">
          <a href="#colecciones">Colecciones</a>
          <a href="#productos">Favoritos</a>
          <a href="#envios">Envíos y pagos</a>
          <a href="#contacto">Contacto</a>
        </nav>
      </div>
      <p class="copyright">© <span id="year"></span> Sugar Plum. Hecho con cariño.</p>
    </div>
  </footer>

  <script>
    const menuButton = document.querySelector(".menu-toggle");
    const navLinks = document.querySelector(".nav-links");

    menuButton.addEventListener("click", () => {
      const isOpen = navLinks.classList.toggle("open");
      menuButton.setAttribute("aria-expanded", isOpen);
      menuButton.textContent = isOpen ? "×" : "☰";
    });

    navLinks.querySelectorAll("a").forEach(link => {
      link.addEventListener("click", () => {
        navLinks.classList.remove("open");
        menuButton.setAttribute("aria-expanded", "false");
        menuButton.textContent = "☰";
      });
    });

    document.getElementById("year").textContent = new Date().getFullYear();
  </script>
</body>
</html>
