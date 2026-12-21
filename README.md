<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SALAAR: Part 1 – Ceasefire | Official Tribute Landing Page</title>
  <meta
    name="description"
    content="Explore the dark cinematic world of Salaar: Part 1 – Ceasefire (2023), directed by Prashanth Neel and starring Prabhas as Deva and Prithviraj Sukumaran as Varadha."
  />
  <meta name="theme-color" content="#08080a" />
  <style>
    :root {
      --bg-void: #070709;
      --bg-charcoal: #111115;
      --bg-elevated: #18181f;
      --crimson: #9e1b1b;
      --crimson-bright: #cf2626;
      --gold: #c9a15a;
      --gold-bright: #e5c37e;
      --text-main: #eceae4;
      --text-muted: #9e9b93;
      --border-subtle: rgba(201, 161, 90, 0.18);
      --border-strong: rgba(201, 161, 90, 0.42);
      --shadow-deep: 0 24px 60px rgba(0, 0, 0, 0.72);
      --font-display: "Cinzel", "Trajan Pro", Georgia, "Times New Roman", serif;
      --font-sans: "Inter", "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      --radius-sm: 4px;
      --radius-md: 8px;
      --transition: 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }

    *,
    *::before,
    *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      background-color: var(--bg-void);
      color: var(--text-main);
      font-family: var(--font-sans);
      line-height: 1.65;
    }

    body {
      overflow-x: hidden;
      background:
        radial-gradient(circle at 20% 0%, rgba(158, 27, 27, 0.14), transparent 42%),
        radial-gradient(circle at 82% 28%, rgba(201, 161, 90, 0.08), transparent 40%),
        var(--bg-void);
    }

    img {
      display: block;
      max-width: 100%;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button {
      font: inherit;
      cursor: pointer;
    }

    :focus-visible {
      outline: 2px solid var(--gold-bright);
      outline-offset: 3px;
    }

    .container {
      width: min(1180px, 92%);
      margin-inline: auto;
    }

    .section {
      padding: clamp(4.5rem, 8vw, 7.5rem) 0;
      position: relative;
    }

    .section-eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 0.7rem;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.28em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 0.85rem;
    }

    .section-eyebrow::before {
      content: "";
      width: 28px;
      height: 1px;
      background: linear-gradient(90deg, var(--crimson-bright), var(--gold));
    }

    .section-title {
      font-family: var(--font-display);
      font-size: clamp(2rem, 4.2vw, 3.25rem);
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      line-height: 1.12;
      color: var(--text-main);
      margin-bottom: 1.25rem;
    }

    .section-lead {
      color: var(--text-muted);
      max-width: 62ch;
      font-size: 1.02rem;
    }

    /* Navigation */
    .navbar {
      position: fixed;
      top: 0;
      inset-inline: 0;
      z-index: 1000;
      padding: 1.15rem 0;
      transition: background-color var(--transition), border-color var(--transition), padding var(--transition);
      border-bottom: 1px solid transparent;
    }

    .navbar.scrolled {
      background-color: rgba(7, 7, 9, 0.9);
      backdrop-filter: blur(12px);
      border-bottom-color: var(--border-subtle);
      padding: 0.8rem 0;
    }

    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1.5rem;
    }

    .brand {
      font-family: var(--font-display);
      font-size: 1.35rem;
      font-weight: 700;
      letter-spacing: 0.24em;
      text-transform: uppercase;
      color: var(--gold-bright);
    }

    .brand span {
      color: var(--crimson-bright);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 2rem;
      list-style: none;
    }

    .nav-links a {
      font-size: 0.82rem;
      font-weight: 600;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      color: var(--text-muted);
      position: relative;
      padding-bottom: 0.25rem;
      transition: color var(--transition);
    }

    .nav-links a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 0;
      height: 1.5px;
      background: linear-gradient(90deg, var(--crimson-bright), var(--gold));
      transition: width var(--transition);
    }

    .nav-links a:hover,
    .nav-links a:focus-visible {
      color: var(--text-main);
    }

    .nav-links a:hover::after,
    .nav-links a:focus-visible::after {
      width: 100%;
    }

    .nav-toggle {
      display: none;
      width: 42px;
      height: 42px;
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-sm);
      background: rgba(17, 17, 21, 0.8);
      color: var(--gold-bright);
      align-items: center;
      justify-content: center;
      flex-direction: column;
      gap: 5px;
    }

    .nav-toggle span {
      width: 20px;
      height: 2px;
      background: currentColor;
      transition: transform var(--transition), opacity var(--transition);
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.65rem;
      padding: 0.92rem 1.85rem;
      border-radius: var(--radius-sm);
      font-size: 0.84rem;
      font-weight: 700;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      border: 1px solid transparent;
      transition: transform var(--transition), background-color var(--transition), border-color var(--transition), box-shadow var(--transition);
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--crimson-bright), #6f1010);
      color: #fff;
      border-color: rgba(229, 195, 126, 0.35);
      box-shadow: 0 12px 32px rgba(158, 27, 27, 0.38);
    }

    .btn-primary:hover {
      box-shadow: 0 16px 38px rgba(207, 38, 38, 0.52);
    }

    .btn-secondary {
      background: rgba(17, 17, 21, 0.68);
      color: var(--gold-bright);
      border-color: var(--border-strong);
      backdrop-filter: blur(6px);
    }

    .btn-secondary:hover {
      background: rgba(201, 161, 90, 0.14);
      border-color: var(--gold-bright);
    }

    /* Hero */
    .hero {
      position: relative;
      min-height: 100svh;
      display: grid;
      place-items: center;
      padding: 7rem 0 5rem;
      overflow: hidden;
      isolation: isolate;
    }

    .hero-bg {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      z-index: -3;
      transform: scale(1.04);
      filter: contrast(1.08) brightness(0.76);
    }

    .hero::before {
      content: "";
      position: absolute;
      inset: 0;
      z-index: -2;
      background:
        radial-gradient(circle at 50% 42%, rgba(158, 27, 27, 0.24), transparent 55%),
        linear-gradient(180deg, rgba(7, 7, 9, 0.72) 0%, rgba(7, 7, 9, 0.35) 45%, var(--bg-void) 100%);
    }

    .ember-canvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: -1;
      pointer-events: none;
    }

    .hero-content {
      text-align: center;
      max-width: 900px;
      padding-inline: 1rem;
    }

    .hero-kicker {
      display: inline-block;
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.38em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 1.1rem;
    }

    .hero-title {
      font-family: var(--font-display);
      font-size: clamp(3.6rem, 12vw, 8.8rem);
      font-weight: 900;
      letter-spacing: 0.18em;
      line-height: 0.95;
      text-transform: uppercase;
      margin-right: -0.18em;
      background: linear-gradient(180deg, #fff8e7 0%, var(--gold-bright) 48%, #7d5b28 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      filter: drop-shadow(0 18px 36px rgba(0, 0, 0, 0.85));
    }

    .hero-subtitle {
      font-family: var(--font-display);
      font-size: clamp(0.95rem, 2vw, 1.35rem);
      letter-spacing: 0.36em;
      text-transform: uppercase;
      color: var(--crimson-bright);
      margin-top: 0.65rem;
      margin-bottom: 1.8rem;
      font-weight: 700;
    }

    .hero-tagline {
      font-size: clamp(1.05rem, 2.2vw, 1.45rem);
      font-weight: 500;
      color: var(--text-main);
      letter-spacing: 0.04em;
      max-width: 44ch;
      margin: 0 auto 2.5rem;
      text-shadow: 0 4px 20px rgba(0, 0, 0, 0.9);
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 1rem;
    }

    .scroll-cue {
      position: absolute;
      bottom: 1.8rem;
      left: 50%;
      transform: translateX(-50%);
      width: 24px;
      height: 40px;
      border: 1px solid rgba(229, 195, 126, 0.45);
      border-radius: 999px;
      display: flex;
      justify-content: center;
      padding-top: 7px;
    }

    .scroll-cue::before {
      content: "";
      width: 3px;
      height: 8px;
      border-radius: 2px;
      background: var(--gold-bright);
      animation: scrollPulse 1.8s infinite;
    }

    @keyframes scrollPulse {
      0% { transform: translateY(0); opacity: 1; }
      100% { transform: translateY(14px); opacity: 0; }
    }

    /* About Section */
    .about-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: clamp(2rem, 5vw, 4.5rem);
      align-items: center;
    }

    .about-copy p {
      color: var(--text-muted);
      margin-bottom: 1.15rem;
      font-size: 1.02rem;
    }

    .themes-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 1rem;
      margin-top: 2rem;
    }

    .theme-card {
      background: linear-gradient(180deg, rgba(24, 24, 31, 0.9), rgba(14, 14, 18, 0.95));
      border: 1px solid var(--border-subtle);
      border-left: 3px solid var(--crimson-bright);
      border-radius: var(--radius-sm);
      padding: 1.05rem 1.15rem;
      transition: border-color var(--transition), transform var(--transition);
    }

    .theme-card:hover {
      border-color: var(--border-strong);
      transform: translateY(-3px);
    }

    .theme-card h3 {
      font-family: var(--font-display);
      font-size: 0.95rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--gold-bright);
      margin-bottom: 0.3rem;
    }

    .theme-card p {
      font-size: 0.88rem;
      margin: 0;
      color: var(--text-muted);
    }

    .poster-frame {
      position: relative;
      border-radius: var(--radius-md);
      overflow: hidden;
      border: 1px solid var(--border-strong);
      box-shadow: var(--shadow-deep);
      aspect-ratio: 3 / 4;
      background: var(--bg-charcoal);
    }

    .poster-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.7s ease;
    }

    .poster-frame:hover img {
      transform: scale(1.04);
    }

    /* Characters */
    .characters-section {
      background: linear-gradient(180deg, var(--bg-void), var(--bg-charcoal), var(--bg-void));
    }

    .characters-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 2rem;
      margin-top: 2.75rem;
    }

    .character-card {
      background: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      overflow: hidden;
      box-shadow: var(--shadow-deep);
      transition: transform var(--transition), border-color var(--transition);
    }

    .character-card:hover {
      transform: translateY(-6px);
      border-color: var(--border-strong);
    }

    .character-media {
      position: relative;
      aspect-ratio: 16 / 11;
      overflow: hidden;
      background: #0c0c10;
    }

    .character-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.65s ease;
    }

    .character-card:hover .character-media img {
      transform: scale(1.06);
    }

    .character-badge {
      position: absolute;
      top: 1rem;
      left: 1rem;
      padding: 0.32rem 0.75rem;
      background: rgba(7, 7, 9, 0.82);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-sm);
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--gold-bright);
    }

    .character-body {
      padding: 1.75rem;
    }

    .character-actor {
      font-size: 0.8rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--crimson-bright);
      font-weight: 700;
      margin-bottom: 0.35rem;
    }

    .character-name {
      font-family: var(--font-display);
      font-size: 1.85rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--text-main);
      margin-bottom: 0.75rem;
    }

    .character-desc {
      color: var(--text-muted);
      font-size: 0.96rem;
    }

    /* Gallery */
    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 1.25rem;
      margin-top: 2.75rem;
    }

    .gallery-item {
      position: relative;
      aspect-ratio: 16 / 10;
      border-radius: var(--radius-md);
      overflow: hidden;
      border: 1px solid var(--border-subtle);
      background: var(--bg-charcoal);
      cursor: pointer;
    }

    .gallery-item img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1), filter var(--transition);
    }

    .gallery-caption {
      position: absolute;
      inset: auto 0 0 0;
      padding: 1.35rem 1.15rem 1rem;
      background: linear-gradient(180deg, transparent, rgba(7, 7, 9, 0.92));
      transform: translateY(14px);
      opacity: 0;
      transition: transform var(--transition), opacity var(--transition);
    }

    .gallery-caption span {
      display: block;
      font-family: var(--font-display);
      font-size: 0.95rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--gold-bright);
    }

    .gallery-item:hover img {
      transform: scale(1.09);
      filter: brightness(1.08);
    }

    .gallery-item:hover .gallery-caption,
    .gallery-item:focus-visible .gallery-caption {
      transform: translateY(0);
      opacity: 1;
    }

    /* Movie Information */
    .info-section {
      background: linear-gradient(180deg, var(--bg-void), #0e0e13, var(--bg-void));
    }

    .info-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 1.25rem;
      margin-top: 2.5rem;
    }

    .info-card {
      background: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 1.45rem 1.5rem;
      transition: border-color var(--transition), transform var(--transition);
    }

    .info-card:hover {
      border-color: var(--border-strong);
      transform: translateY(-3px);
    }

    .info-label {
      font-size: 0.74rem;
      font-weight: 700;
      letter-spacing: 0.24em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 0.45rem;
    }

    .info-value {
      font-family: var(--font-display);
      font-size: 1.18rem;
      letter-spacing: 0.04em;
      color: var(--text-main);
    }

    /* Trailer */
    .video-frame {
      margin-top: 2.5rem;
      position: relative;
      width: 100%;
      aspect-ratio: 16 / 9;
      border-radius: var(--radius-md);
      overflow: hidden;
      border: 1px solid var(--border-strong);
      box-shadow: var(--shadow-deep);
      background: #000;
    }

    .video-frame iframe {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: 0;
    }

    .trailer-note {
      margin-top: 1rem;
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    .trailer-note a {
      color: var(--gold-bright);
      text-decoration: underline;
      text-underline-offset: 3px;
    }

    /* Footer */
    .footer {
      border-top: 1px solid var(--border-subtle);
      background: #050507;
      padding: 3.5rem 0 2.75rem;
    }

    .footer-inner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1.5rem;
    }

    .footer-title {
      font-family: var(--font-display);
      font-size: 1.35rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--gold-bright);
      margin-bottom: 0.35rem;
    }

    .footer-copy {
      color: var(--text-muted);
      font-size: 0.86rem;
    }

    .social-links {
      display: flex;
      align-items: center;
      gap: 0.85rem;
      list-style: none;
    }

    .social-links a {
      padding: 0.5rem 0.9rem;
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-sm);
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--text-muted);
      transition: border-color var(--transition), color var(--transition), transform var(--transition);
    }

    .social-links a:hover {
      border-color: var(--gold-bright);
      color: var(--gold-bright);
      transform: translateY(-2px);
    }

    .back-to-top {
      padding: 0.6rem 1.1rem;
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-sm);
      background: rgba(17, 17, 21, 0.9);
      color: var(--gold-bright);
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      transition: background-color var(--transition), transform var(--transition);
    }

    .back-to-top:hover {
      background: rgba(201, 161, 90, 0.16);
      transform: translateY(-2px);
    }

    /* Scroll reveal */
    .reveal {
      opacity: 0;
      transform: translateY(26px);
      transition: opacity 0.75s ease, transform 0.75s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }

    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }
      .reveal {
        opacity: 1;
        transform: none;
        transition: none;
      }
      .scroll-cue::before {
        animation: none;
      }
    }

    @media (max-width: 960px) {
      .about-grid,
      .characters-grid {
        grid-template-columns: 1fr;
      }

      .poster-frame {
        max-width: 440px;
        margin-inline: auto;
      }

      .gallery-grid,
      .info-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    @media (max-width: 720px) {
      .nav-toggle {
        display: inline-flex;
      }

      .nav-links {
        position: absolute;
        top: 100%;
        inset-inline: 0;
        background: rgba(7, 7, 9, 0.97);
        border-bottom: 1px solid var(--border-subtle);
        flex-direction: column;
        padding: 1.5rem 0;
        gap: 1.15rem;
        transform: translateY(-12px);
        opacity: 0;
        pointer-events: none;
        transition: opacity var(--transition), transform var(--transition);
      }

      .nav-links.open {
        transform: translateY(0);
        opacity: 1;
        pointer-events: auto;
      }

      .themes-grid,
      .gallery-grid,
      .info-grid {
        grid-template-columns: 1fr;
      }

      .footer-inner {
        flex-direction: column;
        align-items: flex-start;
      }
    }
  </style>
</head>
<body id="top">
  <header class="navbar" id="navbar">
    <div class="container nav-inner">
      <a href="#top" class="brand" aria-label="Salaar Home">SALAAR<span>.</span></a>
      <button
        class="nav-toggle"
        id="navToggle"
        type="button"
        aria-label="Toggle navigation menu"
        aria-expanded="false"
        aria-controls="navLinks"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>
      <nav aria-label="Primary navigation">
        <ul class="nav-links" id="navLinks">
          <li><a href="#about">About</a></li>
          <li><a href="#characters">Characters</a></li>
          <li><a href="#gallery">Gallery</a></li>
          <li><a href="#info">Details</a></li>
          <li><a href="#trailer">Trailer</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" aria-label="Hero showcase">
      <img
        class="hero-bg"
        id="heroBg"
        alt="Original dark atmospheric illustration of smoke, crimson embers, and monolithic steel towers inspired by Salaar"
      />
      <canvas class="ember-canvas" id="emberCanvas" aria-hidden="true"></canvas>
      <div class="hero-content">
        <span class="hero-kicker">An Epic Action Saga</span>
        <h1 class="hero-title">SALAAR</h1>
        <p class="hero-subtitle">Part 1 &ndash; Ceasefire</p>
        <p class="hero-tagline">
          &ldquo;The Most Violent Men... Call One Man... Their Friend.&rdquo;
        </p>
        <div class="hero-actions">
          <a href="#trailer" class="btn btn-primary">Watch Trailer</a>
          <a href="#about" class="btn btn-secondary">Explore Movie</a>
        </div>
      </div>
      <a href="#about" class="scroll-cue" aria-label="Scroll to About section"></a>
    </section>

    <section class="section" id="about">
      <div class="container about-grid">
        <div class="about-copy reveal">
          <span class="section-eyebrow">The World of Khansaar</span>
          <h2 class="section-title">A Pact Forged in Ash and Iron</h2>
          <p>
            Beyond ordinary borders stands a fortified city-state ruled by rival clans, blood
            oaths, and unforgiving ambition. When a fragile truce begins to crack, a quiet
            mechanic living far from the throne is summoned to honor a childhood promise.
          </p>
          <p>
            Stepping back into a storm of armored convoys and shifting alliances, he becomes the
            single force standing between his sworn brother and an empire eager to burn them both.
          </p>
          <div class="themes-grid">
            <article class="theme-card">
              <h3>Friendship</h3>
              <p>A childhood vow that outlasts exile, distance, and war.</p>
            </article>
            <article class="theme-card">
              <h3>Loyalty</h3>
              <p>Unshaken devotion tested inside a city built on betrayal.</p>
            </article>
            <article class="theme-card">
              <h3>Power</h3>
              <p>Rival dynasties fighting for command over a ruthless realm.</p>
            </article>
            <article class="theme-card">
              <h3>Revenge</h3>
              <p>Long-buried fury unleashed the moment the ceasefire ends.</p>
            </article>
          </div>
        </div>
        <div class="poster-frame reveal">
          <img
            id="aboutPoster"
            alt="Original vertical concept poster featuring a silhouetted warrior beneath a crimson eclipse and golden title lines"
          />
        </div>
      </div>
    </section>

    <section class="section characters-section" id="characters">
      <div class="container">
        <div class="reveal">
          <span class="section-eyebrow">Key Figures</span>
          <h2 class="section-title">Two Men, One Fate</h2>
          <p class="section-lead">
            At the heart of the conflict stands an unbreakable bond between a reluctant protector
            and an heir fighting to claim his place.
          </p>
        </div>
        <div class="characters-grid">
          <article class="character-card reveal">
            <div class="character-media">
              <img
                id="charDeva"
                alt="Original dark character silhouette artwork representing Deva in coal smoke and crimson light"
              />
              <span class="character-badge">The Protector</span>
            </div>
            <div class="character-body">
              <p class="character-actor">Prabhas as</p>
              <h3 class="character-name">Deva</h3>
              <p class="character-desc">
                Calm in exile and unstoppable in battle, Deva keeps his past locked away until a
                single call from his friend draws him back into the fire.
              </p>
            </div>
          </article>
          <article class="character-card reveal">
            <div class="character-media">
              <img
                id="charVaradha"
                alt="Original dark character silhouette artwork representing Varadha in antique gold and shadow"
              />
              <span class="character-badge">The Heir</span>
            </div>
            <div class="character-body">
              <p class="character-actor">Prithviraj Sukumaran as</p>
              <h3 class="character-name">Varadha</h3>
              <p class="character-desc">
                Sharp, composed, and surrounded by conspirators inside Khansaar, Varadha trusts
                only one ally when the battle for succession turns deadly.
              </p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="gallery">
      <div class="container">
        <div class="reveal">
          <span class="section-eyebrow">Concept Visuals</span>
          <h2 class="section-title">Frames of Fire &amp; Steel</h2>
          <p class="section-lead">
            Original dark-palette illustrations inspired by the industrial scale, monsoon nights,
            and ember-lit atmosphere of the film.
          </p>
        </div>
        <div class="gallery-grid" id="galleryGrid"></div>
      </div>
    </section>

    <section class="section info-section" id="info">
      <div class="container">
        <div class="reveal">
          <span class="section-eyebrow">Production Profile</span>
          <h2 class="section-title">Movie Information</h2>
        </div>
        <div class="info-grid">
          <article class="info-card reveal">
            <p class="info-label">Movie</p>
            <p class="info-value">Salaar: Part 1 &ndash; Ceasefire</p>
          </article>
          <article class="info-card reveal">
            <p class="info-label">Director</p>
            <p class="info-value">Prashanth Neel</p>
          </article>
          <article class="info-card reveal">
            <p class="info-label">Lead Actor</p>
            <p class="info-value">Prabhas</p>
          </article>
          <article class="info-card reveal">
            <p class="info-label">Genre</p>
            <p class="info-value">Action / Thriller</p>
          </article>
          <article class="info-card reveal">
            <p class="info-label">Language</p>
            <p class="info-value">Telugu</p>
          </article>
          <article class="info-card reveal">
            <p class="info-label">Release Year</p>
            <p class="info-value">2023</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="trailer">
      <div class="container">
        <div class="reveal">
          <span class="section-eyebrow">Official Preview</span>
          <h2 class="section-title">Watch the Telugu Trailer</h2>
          <p class="section-lead">
            Experience the thunderous score, stark frames, and scale of Salaar: Part 1 &ndash;
            Ceasefire.
          </p>
        </div>
        <div class="video-frame reveal">
          <iframe
            src="https://youtube.com"
            title="Salaar: Part 1 – Ceasefire Official Telugu Trailer"
            loading="lazy"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
            allowfullscreen
          ></iframe>
        </div>
        <p class="trailer-note">
          If video embeds are restricted in your browser, watch directly on
          <a
            href="https://www.youtube.com/watch?v=4GPvYMKtrtI"
            target="_blank"
            rel="noopener noreferrer"
          >YouTube (Hombale Films)</a>.
        </p>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-inner">
      <div>
        <p class="footer-title">Salaar: Part 1 &ndash; Ceasefire</p>
        <p class="footer-copy">
          &copy; <span id="year">2026</span> Fan-made promotional tribute page using original
          procedural artwork. All film titles belong to their respective owners.
        </p>
      </div>
      <ul class="social-links" aria-label="Official studio social links">
        <li>
          <a
            href="https://www.youtube.com/channel/UCarJoVXH0T2pdtcHBu9J8Bw"
            target="_blank"
            rel="noopener noreferrer"
          >YouTube</a>
        </li>
        <li>
          <a
            href="https://www.instagram.com/hombalefilms"
            target="_blank"
            rel="noopener noreferrer"
          >Instagram</a>
        </li>
        <li>
          <a
            href="https://x.com"
            target="_blank"
            rel="noopener noreferrer"
          >X</a>
        </li>
      </ul>
      <button type="button" class="back-to-top" id="backToTop">Back to Top &uarr;</button>
    </div>
  </footer>

  <script>
    (function () {
      function svgDataUri(markup) {
        return "data:image/svg+xml;charset=UTF-8," + encodeURIComponent(markup.trim());
      }

      const fallbackArtwork = svgDataUri(`
        <svg xmlns="http://w3.org" viewBox="0 0 800 500">
          <defs>
            <linearGradient id="fb" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#0b0b0e"/>
              <stop offset="55%" stop-color="#2a0c0c"/>
              <stop offset="100%" stop-color="#09090c"/>
            </linearGradient>
          </defs>
          <rect width="800" height="500" fill="url(#fb)"/>
          <circle cx="400" cy="240" r="110" fill="none" stroke="#c9a15a" stroke-opacity="0.45" stroke-width="2"/>
          <text x="400" y="250" text-anchor="middle" fill="#e5c37e" font-family="Georgia, serif" font-size="36" letter-spacing="10">SALAAR</text>
        </svg>
      `);

      function assignArtwork(img, src) {
        img.onerror = function () {
          if (img.src !== fallbackArtwork) {
            img.src = fallbackArtwork;
          }
        };
        img.src = src;
      }

      const heroArtwork = svgDataUri(`
        <svg xmlns="http://w3.org" viewBox="0 0 1600 900">
          <defs>
            <radialGradient id="glow" cx="50%" cy="44%" r="48%">
              <stop offset="0%" stop-color="#9e1b1b" stop-opacity="0.72"/>
              <stop offset="45%" stop-color="#290c0c" stop-opacity="0.45"/>
              <stop offset="100%" stop-color="#070709" stop-opacity="1"/>
            </radialGradient>
            <linearGradient id="beam" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#e5c37e" stop-opacity="0.22"/>
              <stop offset="100%" stop-color="#070709" stop-opacity="0"/>
            </linearGradient>
          </defs>
          <rect width="1600" height="900" fill="#070709"/>
          <rect width="1600" height="900" fill="url(#glow)"/>
          <polygon points="520,0 1080,0 1320,900 280,900" fill="url(#beam)"/>
          <circle cx="800" cy="395" r="215" fill="none" stroke="#c9a15a" stroke-opacity="0.24" stroke-width="2"/>
          <circle cx="800" cy="395" r="265" fill="none" stroke="#9e1b1b" stroke-opacity="0.32" stroke-width="1.5"/>
          <g fill="#050507">
            <rect x="0" y="560" width="170" height="340"/>
            <rect x="145" y="470" width="120" height="430"/>
            <polygon points="240,900 240,520 355,465 355,900"/>
            <rect x="1260" y="455" width="125" height="445"/>
            <rect x="1370" y="535" width="230" height="365"/>
            <polygon points="1165,900 1165,540 1280,490 1280,900"/>
            <rect x="0" y="745" width="1600" height="155"/>
          </g>
        </svg>
      `);

      const posterArtwork = svgDataUri(`
        <svg xmlns="http://w3.org" viewBox="0 0 600 800">
          <defs>
            <radialGradient id="sun" cx="50%" cy="38%" r="36%">
              <stop offset="0%" stop-color="#cf2626"/>
              <stop offset="65%" stop-color="#6e1111" stop-opacity="0.8"/>
              <stop offset="100%" stop-color="#09090d" stop-opacity="0"/>
            </radialGradient>
          </defs>
          <rect width="600" height="800" fill="#09090d"/>
          <rect width="600" height="800" fill="url(#sun)"/>
          <circle cx="300" cy="300" r="150" fill="#8f1717" stroke="#e5c37e" stroke-opacity="0.55" stroke-width="2"/>
          <path d="M235 640 L255 425 Q300 390 345 425 L365 640 Z" fill="#070709"/>
          <circle cx="300" cy="368" r="34" fill="#070709"/>
          <rect x="180" y="640" width="240" height="160" fill="#070709"/>
          <line x1="90" y1="680" x2="510" y2="680" stroke="#c9a15a" stroke-opacity="0.55" stroke-width="1.5"/>
          <text x="300" y="726" text-anchor="middle" fill="#e5c37e" font-family="Georgia, serif" font-size="38" font-weight="700" letter-spacing="10">SALAAR</text>
          <text x="300" y="756" text-anchor="middle" fill="#cf2626" font-family="Georgia, serif" font-size="13" letter-spacing="6">CEASEFIRE</text>
        </svg>
      `);

      const devaArtwork = svgDataUri(`
        <svg xmlns="http://w3.org" viewBox="0 0 800 550">
          <defs>
            <radialGradient id="dGlow" cx="52%" cy="40%" r="48%">
              <stop offset="0%" stop-color="#b81d1d" stop-opacity="0.85"/>
              <stop offset="100%" stop-color="#09090c"/>
            </radialGradient>
          </defs>
          <rect width="800" height="550" fill="url(#dGlow)"/>
          <line x1="120" y1="470" x2="680" y2="110" stroke="#e5c37e" stroke-opacity="0.22" stroke-width="3"/>
          <circle cx="400" cy="205" r="56" fill="#060608"/>
          <path d="M265 550 L315 290 Q400 245 485 290 L535 550 Z" fill="#060608"/>
          <text x="60" y="500" fill="#e5c37e" fill-opacity="0.2" font-family="Georgia, serif" font-size="68" letter-spacing="12">DEVA</text>
        </svg>
      `);

      const varadhaArtwork = svgDataUri(`
        <svg xmlns="http://w3.org" viewBox="0 0 800 550">
          <defs>
            <radialGradient id="vGlow" cx="48%" cy="38%" r="48%">
              <stop offset="0%" stop-color="#c9a15a" stop-opacity="0.58"/>
              <stop offset="55%" stop-color="#2b1e0e" stop-opacity="0.4"/>
              <stop offset="100%" stop-color="#09090c"/>
            </radialGradient>
          </defs>
          <rect width="800" height="550" fill="url(#vGlow)"/>
          <polygon points="400,72 555,375 245,375" fill="none" stroke="#e5c37e" stroke-opacity="0.28" stroke-width="2"/>
          <circle cx="400" cy="205" r="54" fill="#060608"/>
          <path d="M275 550 L325 288 Q400 248 475 288 L525 550 Z" fill="#060608"/>
          <text x="60" y="500" fill="#e5c37e" fill-opacity="0.2" font-family="Georgia, serif" font-size="62" letter-spacing="10">VARADHA</text>
        </svg>
      `);

      const galleryScenes = [
        { title: "Iron Gate of Khansaar", accent: "#cf2626", motif: "gate" },
        { title: "Coal Dust & Monsoon", accent: "#c9a15a", motif: "rain" },
        { title: "Convoy at Midnight", accent: "#b82222", motif: "convoy" },
        { title: "The Broken Truce", accent: "#e5c37e", motif: "eclipse" },
        { title: "Foundry of Steel", accent: "#a81d1d", motif: "pillars" },
        { title: "Oath Under Embers", accent: "#c9a15a", motif: "horizon" }
      ];

      function buildSceneUri(scene) {
        let shape = "";
        if (scene.motif === "gate") {
          shape = `<path d="M210 500 V150 H590 V500 M290 500 V220 H510 V500" fill="none" stroke="${scene.accent}" stroke-opacity="0.55" stroke-width="6"/>`;
        } else if (scene.motif === "rain") {
          shape = `<g stroke="${scene.accent}" stroke-opacity="0.4" stroke-width="2">
            <line x1="160" y1="60" x2="80" y2="460"/><line x1="290" y1="30" x2="210" y2="460"/>
            <line x1="430" y1="50" x2="350" y2="460"/><line x1="570" y1="20" x2="490" y2="460"/>
            <line x1="700" y1="70" x2="620" y2="460"/>
          </g>`;
        } else if (scene.motif === "convoy") {
          shape = `<circle cx="290" cy="310" r="24" fill="${scene.accent}" fill-opacity="0.85"/>
                   <circle cx="510" cy="310" r="24" fill="${scene.accent}" fill-opacity="0.85"/>
                   <rect x="240" y="250" width="320" height="90" fill="none" stroke="#e5c37e" stroke-opacity="0.35" stroke-width="3"/>`;
        } else if (scene.motif === "eclipse") {
          shape = `<circle cx="400" cy="240" r="115" fill="none" stroke="${scene.accent}" stroke-width="5" stroke-opacity="0.72"/>
                   <circle cx="408" cy="240" r="102" fill="#070709"/>`;
        } else if (scene.motif === "pillars") {
          shape = `<g fill="#050507" stroke="${scene.accent}" stroke-opacity="0.35" stroke-width="2">
            <rect x="110" y="70" width="75" height="430"/><rect x="275" y="40" width="75" height="460"/>
            <rect x="450" y="40" width="75" height="460"/><rect x="615" y="70" width="75" height="430"/>
          </g>`;
        } else {
          shape = `<line x1="60" y1="315" x2="740" y2="315" stroke="${scene.accent}" stroke-width="3" stroke-opacity="0.7"/>
                   <circle cx="400" cy="315" r="130" fill="${scene.accent}" fill-opacity="0.22"/>`;
        }
        return svgDataUri(`
          <svg xmlns="http://w3.org" viewBox="0 0 800 500">
            <defs>
              <radialGradient id="sg" cx="50%" cy="46%" r="55%">
                <stop offset="0%" stop-color="${scene.accent}" stop-opacity="0.36"/>
                <stop offset="100%" stop-color="#070709"/>
              </radialGradient>
            </defs>
            <rect width="800" height="500" fill="url(#sg)"/>
            ${shape}
          </svg>
        `);
      }

      assignArtwork(document.getElementById("heroBg"), heroArtwork);
      assignArtwork(document.getElementById("aboutPoster"), posterArtwork);
      assignArtwork(document.getElementById("charDeva"), devaArtwork);
      assignArtwork(document.getElementById("charVaradha"), varadhaArtwork);

      const galleryGrid = document.getElementById("galleryGrid");
      galleryScenes.forEach(function (scene) {
        const figure = document.createElement("figure");
        figure.className = "gallery-item reveal";
        figure.tabIndex = 0;

        const img = document.createElement("img");
        img.alt = "Original dark concept illustration titled " + scene.title;
        img.loading = "lazy";
        assignArtwork(img, buildSceneUri(scene));

        const caption = document.createElement("figcaption");
        caption.className = "gallery-caption";
        const label = document.createElement("span");
        label.textContent = scene.title;
        caption.appendChild(label);

        figure.appendChild(img);
        figure.appendChild(caption);
        galleryGrid.appendChild(figure);
      });

      // Navbar scroll state & mobile toggle
      const navbar = document.getElementById("navbar");
      const navToggle = document.getElementById("navToggle");
      const navLinks = document.getElementById("navLinks");

      function updateNavbar() {
        navbar.classList.toggle("scrolled", window.scrollY > 40);
      }
      window.addEventListener("scroll", updateNavbar, { passive: true });
      updateNavbar();

      navToggle.addEventListener("click", function () {
        const isOpen = navLinks.classList.toggle("open");
        navToggle.setAttribute("aria-expanded", String(isOpen));
      });

      navLinks.addEventListener("click", function (event) {
        if (event.target.tagName === "A") {
          navLinks.classList.remove("open");
          navToggle.setAttribute("aria-expanded", "false");
        }
      });

      document.getElementById("backToTop").addEventListener("click", function () {
        window.scrollTo({ top: 0, behavior: "smooth" });
      });

      document.getElementById("year").textContent = String(new Date().getFullYear());

      // Reveal on scroll
      const revealEls = document.querySelectorAll(".reveal");
      if ("IntersectionObserver" in window) {
        const observer = new IntersectionObserver(
          function (entries, obs) {
            entries.forEach(function (entry) {
              if (entry.isIntersecting) {
                entry.target.classList.add("visible");
                obs.unobserve(entry.target);
              }
            });
          },
          { threshold: 0.14 }
        );
        revealEls.forEach(function (el) {
          observer.observe(el);
        });
      } else {
        revealEls.forEach(function (el) {
          el.classList.add("visible");
        });
      }

      // Subtle rising embers in hero
      const canvas = document.getElementById("emberCanvas");
      const ctx = canvas.getContext("2d");
      const reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
      let width = 0;
      let height = 0;
      const embers = [];

      function resizeCanvas() {
        width = canvas.width = canvas.offsetWidth;
        height = canvas.height = canvas.offsetHeight;
      }

      if (ctx && !reducedMotion) {
        resizeCanvas();
        window.addEventListener("resize", resizeCanvas);
        for (let i = 0; i < 34; i += 1) {
          embers.push({
            x: Math.random() * width,
            y: Math.random() * height,
            r: 1 + Math.random() * 2.1,
            vy: 0.35 + Math.random() * 0.75,
            vx: (Math.random() - 0.5) * 0.35,
            a: 0.25 + Math.random() * 0.55
          });
        }

        function tick() {
          ctx.clearRect(0, 0, width, height);
          for (let i = 0; i < embers.length; i += 1) {
            const p = embers[i];
            p.y -= p.vy;
            p.x += p.vx;
            if (p.y < -10) {
              p.y = height + 10;
              p.x = Math.random() * width;
            }
            ctx.beginPath();
            ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
            ctx.fillStyle =
              i % 3 === 0
                ? "rgba(229, 195, 126, " + p.a + ")"
                : "rgba(207, 38, 38, " + p.a + ")";
            ctx.fill();
          }
          requestAnimationFrame(tick);
        }
        requestAnimationFrame(tick);
      }
    })();
  </script>
</body>
</html>


