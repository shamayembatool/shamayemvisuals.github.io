<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VideoEdit — Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #0a0612;
      --bg2: #100c1e;
      --purple: #7c3aed;
      --violet: #a855f7;
      --pink: #ec4899;
      --cyan: #22d3ee;
      --yellow: #fbbf24;
      --text: #f1e9ff;
      --muted: #9d8fc0;
      --card: rgba(124,58,237,0.08);
      --border: rgba(168,85,247,0.2);
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--bg);
      color: var(--text);
      overflow-x: hidden;
      cursor: none;
    }

    /* CUSTOM CURSOR */
    .cursor {
      width: 12px; height: 12px;
      background: var(--violet);
      border-radius: 50%;
      position: fixed; top: 0; left: 0;
      pointer-events: none; z-index: 9999;
      transform: translate(-50%,-50%);
      transition: transform 0.1s, width 0.2s, height 0.2s, background 0.2s;
    }
    .cursor-ring {
      width: 36px; height: 36px;
      border: 1.5px solid var(--violet);
      border-radius: 50%;
      position: fixed; top: 0; left: 0;
      pointer-events: none; z-index: 9998;
      transform: translate(-50%,-50%);
      transition: transform 0.18s ease, width 0.2s, height 0.2s;
      opacity: 0.6;
    }
    body:has(a:hover) .cursor, body:has(button:hover) .cursor { width: 20px; height: 20px; background: var(--pink); }
    body:has(a:hover) .cursor-ring, body:has(button:hover) .cursor-ring { width: 56px; height: 56px; opacity: 0.3; }

    /* NOISE OVERLAY */
    body::before {
      content: '';
      position: fixed; inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
      pointer-events: none; z-index: 1; opacity: 0.6;
    }

    /* NAV */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1.2rem 5%;
      background: rgba(10,6,18,0.7);
      backdrop-filter: blur(18px);
      border-bottom: 1px solid var(--border);
    }
    .nav-logo {
      font-family: 'Syne', sans-serif;
      font-weight: 800; font-size: 1.3rem;
      background: linear-gradient(90deg, var(--violet), var(--pink));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    }
    .nav-links { display: flex; gap: 2.4rem; list-style: none; }
    .nav-links a {
      font-size: 0.9rem; font-weight: 500; color: var(--muted);
      text-decoration: none; letter-spacing: 0.04em;
      transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--text); }
    .nav-cta {
      background: linear-gradient(135deg, var(--purple), var(--pink));
      border: none; color: #fff;
      padding: 0.6rem 1.4rem; border-radius: 100px;
      font-family: 'DM Sans', sans-serif; font-size: 0.88rem; font-weight: 500;
      cursor: none; transition: transform 0.2s, box-shadow 0.2s;
    }
    .nav-cta:hover { transform: scale(1.05); box-shadow: 0 0 24px rgba(168,85,247,0.5); }

    /* HERO */
    #home {
      min-height: 100vh; padding: 0 5%;
      display: flex; align-items: center;
      position: relative; overflow: hidden;
    }
    .hero-glow {
      position: absolute;
      border-radius: 50%; filter: blur(90px); pointer-events: none;
    }
    .glow-1 { width: 500px; height: 500px; background: rgba(124,58,237,0.28); top: -80px; left: -100px; }
    .glow-2 { width: 400px; height: 400px; background: rgba(236,72,153,0.18); top: 200px; right: -80px; }
    .glow-3 { width: 300px; height: 300px; background: rgba(34,211,238,0.12); bottom: 0; left: 40%; }

    .hero-content { position: relative; z-index: 2; max-width: 700px; padding-top: 6rem; }
    .hero-badge {
      display: inline-flex; align-items: center; gap: 0.5rem;
      background: rgba(124,58,237,0.15); border: 1px solid var(--border);
      padding: 0.4rem 1rem; border-radius: 100px;
      font-size: 0.8rem; color: var(--violet); font-weight: 500;
      margin-bottom: 1.6rem;
      animation: fadeUp 0.6s ease both;
    }
    .badge-dot { width: 7px; height: 7px; background: var(--violet); border-radius: 50%; animation: pulse 2s infinite; }
    @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.5;transform:scale(1.4)} }

    .hero-title {
      font-family: 'Syne', sans-serif;
      font-size: clamp(2.8rem, 6vw, 5.5rem);
      font-weight: 800; line-height: 1.05;
      letter-spacing: -0.02em;
      animation: fadeUp 0.7s 0.1s ease both;
    }
    .hero-title .grad {
      background: linear-gradient(90deg, var(--violet) 0%, var(--pink) 50%, var(--cyan) 100%);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      background-size: 200%; animation: gradShift 4s linear infinite;
    }
    @keyframes gradShift { 0%{background-position:0%} 100%{background-position:200%} }

    .hero-sub {
      font-size: 1.05rem; color: var(--muted); line-height: 1.7;
      margin-top: 1.4rem; max-width: 520px;
      animation: fadeUp 0.7s 0.2s ease both;
    }
    .hero-actions { display: flex; gap: 1rem; margin-top: 2.4rem; flex-wrap: wrap; animation: fadeUp 0.7s 0.3s ease both; }
    .btn-primary {
      background: linear-gradient(135deg, var(--purple), var(--pink));
      border: none; color: #fff; padding: 0.85rem 2rem;
      border-radius: 100px; font-family: 'DM Sans'; font-size: 0.95rem; font-weight: 500;
      cursor: none; transition: transform 0.2s, box-shadow 0.2s;
    }
    .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 8px 32px rgba(168,85,247,0.4); }
    .btn-outline {
      background: transparent; border: 1px solid var(--border);
      color: var(--text); padding: 0.85rem 2rem;
      border-radius: 100px; font-family: 'DM Sans'; font-size: 0.95rem; font-weight: 500;
      cursor: none; transition: border-color 0.2s, background 0.2s;
    }
    .btn-outline:hover { border-color: var(--violet); background: rgba(124,58,237,0.1); }

    .hero-stats {
      display: flex; gap: 2.5rem; margin-top: 3.5rem;
      animation: fadeUp 0.7s 0.4s ease both;
    }
    .stat-num {
      font-family: 'Syne'; font-size: 1.9rem; font-weight: 800;
      background: linear-gradient(90deg, var(--violet), var(--pink));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    }
    .stat-label { font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

    /* FLOATING BADGES */
    .hero-float {
      position: absolute; right: 5%; top: 50%; transform: translateY(-50%);
      display: flex; flex-direction: column; gap: 1rem; z-index: 2;
    }
    .float-badge {
      background: rgba(16,12,30,0.85); border: 1px solid var(--border);
      backdrop-filter: blur(12px); border-radius: 12px;
      padding: 0.75rem 1rem; display: flex; align-items: center; gap: 0.75rem;
      animation: floatAnim 4s ease-in-out infinite;
    }
    .float-badge:nth-child(2) { animation-delay: -1.5s; }
    .float-badge:nth-child(3) { animation-delay: -3s; }
    @keyframes floatAnim { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-10px)} }
    .float-icon { font-size: 1.4rem; }
    .float-label { font-size: 0.78rem; color: var(--muted); }
    .float-val { font-family: 'Syne'; font-size: 0.95rem; font-weight: 700; color: var(--text); }

    @keyframes fadeUp { from{opacity:0;transform:translateY(24px)} to{opacity:1;transform:translateY(0)} }

    /* SECTION SHARED */
    section { padding: 7rem 5%; position: relative; }
    .section-label {
      font-size: 0.78rem; letter-spacing: 0.14em; text-transform: uppercase;
      color: var(--violet); font-weight: 600; margin-bottom: 0.8rem;
    }
    .section-title {
      font-family: 'Syne'; font-size: clamp(2rem, 4vw, 3.2rem);
      font-weight: 800; line-height: 1.1; letter-spacing: -0.02em;
    }
    .section-title span { color: var(--violet); }
    .section-sub { color: var(--muted); font-size: 1rem; margin-top: 0.8rem; max-width: 480px; line-height: 1.7; }

    /* DIVIDER */
    .divider {
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--border), transparent);
      margin: 0 5%;
    }

    /* VIDEOS SECTION */
    #work { background: var(--bg2); }
    .work-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 3rem; flex-wrap: wrap; gap: 1rem; }

    /* HORIZONTAL SCROLL */
    .scroll-track-wrapper {
      position: relative;
      overflow: hidden;
    }
    .scroll-track-wrapper::before, .scroll-track-wrapper::after {
      content: ''; position: absolute; top: 0; bottom: 0; width: 80px; z-index: 3; pointer-events: none;
    }
    .scroll-track-wrapper::before { left: 0; background: linear-gradient(90deg, var(--bg2), transparent); }
    .scroll-track-wrapper::after { right: 0; background: linear-gradient(-90deg, var(--bg2), transparent); }

    .scroll-track {
      display: flex; gap: 1.5rem;
      overflow-x: auto; padding: 1.5rem 0.5rem 2rem;
      scroll-snap-type: x mandatory;
      scrollbar-width: thin;
      scrollbar-color: var(--purple) transparent;
      -webkit-overflow-scrolling: touch;
    }
    .scroll-track::-webkit-scrollbar { height: 4px; }
    .scroll-track::-webkit-scrollbar-track { background: transparent; }
    .scroll-track::-webkit-scrollbar-thumb { background: var(--purple); border-radius: 4px; }

    .video-card {
      flex: 0 0 340px; scroll-snap-align: start;
      background: var(--card); border: 1px solid var(--border);
      border-radius: 18px; overflow: hidden;
      transition: transform 0.3s, box-shadow 0.3s;
      position: relative;
    }
    .video-card:hover { transform: translateY(-6px); box-shadow: 0 20px 60px rgba(124,58,237,0.25); }

    .video-placeholder {
      width: 100%; height: 200px;
      background: linear-gradient(135deg, rgba(124,58,237,0.15), rgba(236,72,153,0.1));
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      position: relative; gap: 0.75rem;
      border-bottom: 1px solid var(--border);
    }
    .play-btn {
      width: 52px; height: 52px;
      background: linear-gradient(135deg, var(--purple), var(--pink));
      border-radius: 50%; display: flex; align-items: center; justify-content: center;
      font-size: 1.2rem; transition: transform 0.2s, box-shadow 0.2s;
    }
    .video-card:hover .play-btn { transform: scale(1.15); box-shadow: 0 0 32px rgba(168,85,247,0.5); }
    .placeholder-label { font-size: 0.75rem; color: var(--muted); letter-spacing: 0.08em; }

    .video-tag {
      position: absolute; top: 12px; right: 12px;
      font-size: 0.7rem; font-weight: 600; letter-spacing: 0.06em;
      background: rgba(124,58,237,0.4); border: 1px solid var(--border);
      padding: 0.25rem 0.65rem; border-radius: 100px; color: var(--violet);
    }
    .video-info { padding: 1.2rem 1.4rem 1.5rem; }
    .video-title { font-family: 'Syne'; font-size: 1.05rem; font-weight: 700; margin-bottom: 0.4rem; }
    .video-meta { font-size: 0.82rem; color: var(--muted); display: flex; gap: 1rem; }
    .video-meta span { display: flex; align-items: center; gap: 0.3rem; }

    /* SCROLL BUTTONS */
    .scroll-controls { display: flex; gap: 0.75rem; margin-top: 1.5rem; justify-content: center; }
    .scroll-btn {
      width: 42px; height: 42px; border-radius: 50%;
      background: var(--card); border: 1px solid var(--border);
      color: var(--text); font-size: 1rem; cursor: none;
      transition: background 0.2s, border-color 0.2s;
      display: flex; align-items: center; justify-content: center;
    }
    .scroll-btn:hover { background: rgba(124,58,237,0.2); border-color: var(--violet); }

    /* CAROUSEL DESIGNS SECTION */
    #designs { background: var(--bg); }
    .designs-header { margin-bottom: 2.5rem; }
    .carousel-outer { position: relative; }
    .carousel-track {
      display: flex; gap: 1.2rem; overflow: hidden; transition: transform 0.5s cubic-bezier(0.25,0.46,0.45,0.94);
    }
    .design-card {
      flex: 0 0 calc(33.333% - 0.8rem);
      border-radius: 16px; overflow: hidden;
      border: 1px solid var(--border); position: relative;
      aspect-ratio: 4/3; cursor: none;
      transition: transform 0.3s;
    }
    @media(max-width:900px) { .design-card { flex: 0 0 calc(50% - 0.6rem); } }
    @media(max-width:600px) { .design-card { flex: 0 0 100%; } }
    .design-card:hover { transform: scale(1.02); }
    .design-card:hover .design-overlay { opacity: 1; }

    .design-bg {
      width: 100%; height: 100%;
      display: flex; align-items: center; justify-content: center;
      font-family: 'Syne'; font-size: 0.9rem; font-weight: 600;
      color: rgba(255,255,255,0.5); letter-spacing: 0.06em;
      position: relative;
    }
    .design-overlay {
      position: absolute; inset: 0;
      background: rgba(10,6,18,0.6);
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      gap: 0.5rem; opacity: 0; transition: opacity 0.3s;
    }
    .design-overlay-title { font-family: 'Syne'; font-size: 1.1rem; font-weight: 700; }
    .design-overlay-tag { font-size: 0.75rem; color: var(--violet); }

    /* Design card color variants */
    .dc-1 { background: linear-gradient(135deg, #1a0a2e 0%, #3b1068 50%, #1a0a2e 100%); }
    .dc-2 { background: linear-gradient(135deg, #0f172a 0%, #1e1060 50%, #3b0764 100%); }
    .dc-3 { background: linear-gradient(135deg, #1a0040 0%, #7c3aed 50%, #ec4899 100%); }
    .dc-4 { background: linear-gradient(135deg, #0f0f23 0%, #4c1d95 50%, #1e1b4b 100%); }
    .dc-5 { background: linear-gradient(135deg, #18002a 0%, #9333ea 40%, #ec4899 100%); }
    .dc-6 { background: linear-gradient(135deg, #001a2e 0%, #0369a1 50%, #7c3aed 100%); }

    /* Carousel dots and controls */
    .carousel-nav {
      display: flex; align-items: center; justify-content: center;
      gap: 1rem; margin-top: 2rem;
    }
    .carousel-dots { display: flex; gap: 0.5rem; }
    .dot {
      width: 8px; height: 8px; border-radius: 100px;
      background: var(--border); cursor: none; transition: all 0.3s;
    }
    .dot.active { width: 24px; background: var(--violet); }
    .c-btn {
      width: 44px; height: 44px; border-radius: 50%;
      background: var(--card); border: 1px solid var(--border);
      color: var(--text); font-size: 1.1rem; cursor: none;
      display: flex; align-items: center; justify-content: center;
      transition: all 0.2s;
    }
    .c-btn:hover { background: rgba(124,58,237,0.2); border-color: var(--violet); }

    /* ABOUT */
    #about { background: var(--bg2); }
    .about-grid {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 5rem; align-items: center;
    }
    @media(max-width:768px) { .about-grid { grid-template-columns: 1fr; gap: 3rem; } }

    .about-visual {
      position: relative; display: flex; justify-content: center;
    }
    .avatar-frame {
      width: 320px; height: 380px;
      border-radius: 24px; overflow: hidden;
      background: linear-gradient(135deg, rgba(124,58,237,0.2), rgba(236,72,153,0.15));
      border: 1px solid var(--border);
      display: flex; align-items: center; justify-content: center;
      font-size: 6rem; position: relative;
    }
    .avatar-frame::before {
      content: ''; position: absolute;
      inset: -2px; border-radius: 26px;
      background: linear-gradient(135deg, var(--purple), var(--pink), var(--cyan));
      z-index: -1; opacity: 0.4;
    }
    .about-float-card {
      position: absolute; bottom: -20px; right: -20px;
      background: rgba(16,12,30,0.9); border: 1px solid var(--border);
      backdrop-filter: blur(12px); border-radius: 14px;
      padding: 1rem 1.25rem;
    }
    .about-float-card .stat-num { font-size: 1.6rem; }

    .about-text .section-label { margin-bottom: 0.6rem; }
    .about-text .section-title { margin-bottom: 1.2rem; }
    .about-desc { color: var(--muted); line-height: 1.85; margin-bottom: 1.8rem; }

    .skills-grid {
      display: grid; grid-template-columns: repeat(2, 1fr); gap: 0.75rem; margin-bottom: 2rem;
    }
    .skill-pill {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 10px; padding: 0.65rem 1rem;
      font-size: 0.85rem; font-weight: 500;
      display: flex; align-items: center; gap: 0.5rem;
    }
    .skill-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--violet); }

    .social-links { display: flex; gap: 0.75rem; flex-wrap: wrap; }
    .social-link {
      background: var(--card); border: 1px solid var(--border);
      color: var(--text); padding: 0.55rem 1.1rem; border-radius: 100px;
      font-size: 0.82rem; font-weight: 500; text-decoration: none;
      transition: all 0.2s;
    }
    .social-link:hover { border-color: var(--violet); background: rgba(124,58,237,0.15); }

    /* CLIENTS / LOGOS STRIP */
    .clients-strip {
      padding: 3rem 5%;
      background: var(--bg);
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      overflow: hidden;
    }
    .clients-label { text-align: center; font-size: 0.78rem; letter-spacing: 0.12em; color: var(--muted); text-transform: uppercase; margin-bottom: 1.5rem; }
    .clients-track { display: flex; gap: 3rem; animation: marquee 18s linear infinite; width: max-content; }
    @keyframes marquee { from{transform:translateX(0)} to{transform:translateX(-50%)} }
    .client-name {
      font-family: 'Syne'; font-size: 1.1rem; font-weight: 700; color: var(--muted);
      opacity: 0.5; white-space: nowrap; transition: opacity 0.2s;
    }

    /* CONTACT / FOOTER */
    #contact {
      background: var(--bg);
      text-align: center; padding: 8rem 5%;
      position: relative; overflow: hidden;
    }
    #contact .glow-c {
      position: absolute; width: 600px; height: 400px;
      background: radial-gradient(ellipse, rgba(124,58,237,0.2) 0%, transparent 70%);
      top: 50%; left: 50%; transform: translate(-50%,-50%);
      pointer-events: none;
    }
    .contact-title {
      font-family: 'Syne'; font-size: clamp(2rem, 5vw, 4rem);
      font-weight: 800; line-height: 1.1; position: relative; z-index: 1;
    }
    .contact-sub { color: var(--muted); margin: 1.2rem auto 2.5rem; max-width: 460px; line-height: 1.7; position: relative; z-index: 1; }
    .contact-email {
      display: inline-block;
      font-family: 'Syne'; font-size: 1.5rem; font-weight: 700;
      background: linear-gradient(90deg, var(--violet), var(--pink));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      text-decoration: none; margin-bottom: 2rem; position: relative; z-index: 1;
    }

    footer {
      background: var(--bg2); border-top: 1px solid var(--border);
      padding: 2rem 5%; display: flex;
      align-items: center; justify-content: space-between; flex-wrap: gap;
      gap: 1rem;
    }
    .footer-logo { font-family: 'Syne'; font-weight: 800; font-size: 1.1rem;
      background: linear-gradient(90deg, var(--violet), var(--pink));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    }
    footer p { font-size: 0.82rem; color: var(--muted); }

    /* Responsive */
    @media(max-width:900px) {
      .hero-float { display: none; }
      .nav-links { display: none; }
    }
    @media(max-width:600px) {
      .hero-stats { gap: 1.5rem; }
      .video-card { flex: 0 0 280px; }
    }
  </style>
</head>
<body>

  <div class="cursor" id="cursor"></div>
  <div class="cursor-ring" id="cursorRing"></div>

  <!-- NAV -->
  <nav>
    <div class="nav-logo">✦ EDITS</div>
    <ul class="nav-links">
      <li><a href="#home">Home</a></li>
      <li><a href="#work">Work</a></li>
      <li><a href="#designs">Designs</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <button class="nav-cta">Let's Collab →</button>
  </nav>

  <!-- HERO -->
  <section id="home">
    <div class="hero-glow glow-1"></div>
    <div class="hero-glow glow-2"></div>
    <div class="hero-glow glow-3"></div>

    <div class="hero-content">
      <div class="hero-badge">
        <span class="badge-dot"></span>
        Available for freelance projects
      </div>
      <h1 class="hero-title">
        Editing Videos<br>that <span class="grad">Boost</span><br>Your Sales
      </h1>
      <p class="hero-sub">I transform raw footage into high-impact stories — social media reels, brand films, and dynamic content that drives real engagement.</p>
      <div class="hero-actions">
        <button class="btn-primary" onclick="document.getElementById('work').scrollIntoView({behavior:'smooth'})">View My Work</button>
        <button class="btn-outline" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Get In Touch</button>
      </div>
      <div class="hero-stats">
        <div>
          <div class="stat-num">80+</div>
          <div class="stat-label">Videos Delivered</div>
        </div>
        <div>
          <div class="stat-num">40+</div>
          <div class="stat-label">Happy Clients</div>
        </div>
        <div>
          <div class="stat-num">3+</div>
          <div class="stat-label">Years Experience</div>
        </div>
      </div>
    </div>

    <div class="hero-float">
      <div class="float-badge">
        <span class="float-icon">🎬</span>
        <div>
          <div class="float-val">Premiere Pro</div>
          <div class="float-label">Primary Tool</div>
        </div>
      </div>
      <div class="float-badge">
        <span class="float-icon">⚡</span>
        <div>
          <div class="float-val">After Effects</div>
          <div class="float-label">Motion & VFX</div>
        </div>
      </div>
      <div class="float-badge">
        <span class="float-icon">🎵</span>
        <div>
          <div class="float-val">Audio Design</div>
          <div class="float-label">Sound & Music</div>
        </div>
      </div>
    </div>
  </section>

  <!-- CLIENTS STRIP -->
  <div class="clients-strip">
    <div class="clients-label">Trusted by creators & brands worldwide</div>
    <div class="clients-track" id="marqueeTrack">
      <span class="client-name">Brand Studio</span>
      <span class="client-name">CreatorHub</span>
      <span class="client-name">NovaBrands</span>
      <span class="client-name">PulseMedia</span>
      <span class="client-name">VisualLab</span>
      <span class="client-name">ClickContent</span>
      <span class="client-name">Reel&amp;Co</span>
      <span class="client-name">SkyFrame</span>
      <!-- duplicate for seamless loop -->
      <span class="client-name">Brand Studio</span>
      <span class="client-name">CreatorHub</span>
      <span class="client-name">NovaBrands</span>
      <span class="client-name">PulseMedia</span>
      <span class="client-name">VisualLab</span>
      <span class="client-name">ClickContent</span>
      <span class="client-name">Reel&amp;Co</span>
      <span class="client-name">SkyFrame</span>
    </div>
  </div>

  <!-- WORK / VIDEOS -->
  <section id="work">
    <div class="work-header">
      <div>
        <div class="section-label">— Featured Work</div>
        <h2 class="section-title">Recent <span>Edits</span></h2>
        <p class="section-sub">Scroll through to explore projects. Click any card to play.</p>
      </div>
      <button class="btn-outline" style="align-self:flex-end">View All →</button>
    </div>

    <div class="scroll-track-wrapper">
      <div class="scroll-track" id="videoTrack">

        <div class="video-card">
          <div class="video-placeholder">
            <span class="video-tag">Short Film</span>
            <div class="play-btn">▶</div>
            <span class="placeholder-label">VIDEO EMBED HERE</span>
          </div>
          <div class="video-info">
            <div class="video-title">Brand Story — Lumina Co.</div>
            <div class="video-meta">
              <span>⏱ 2:45</span>
              <span>🎨 Cinematic</span>
              <span>📅 2025</span>
            </div>
          </div>
        </div>

        <div class="video-card">
          <div class="video-placeholder" style="background:linear-gradient(135deg,rgba(236,72,153,0.15),rgba(124,58,237,0.1))">
            <span class="video-tag">Reel</span>
            <div class="play-btn" style="background:linear-gradient(135deg,#ec4899,#7c3aed)">▶</div>
            <span class="placeholder-label">VIDEO EMBED HERE</span>
          </div>
          <div class="video-info">
            <div class="video-title">Product Launch — Nova X</div>
            <div class="video-meta">
              <span>⏱ 0:60</span>
              <span>🎨 Dynamic</span>
              <span>📅 2025</span>
            </div>
          </div>
        </div>

        <div class="video-card">
          <div class="video-placeholder" style="background:linear-gradient(135deg,rgba(34,211,238,0.12),rgba(124,58,237,0.15))">
            <span class="video-tag">Social</span>
            <div class="play-btn" style="background:linear-gradient(135deg,#22d3ee,#7c3aed)">▶</div>
            <span class="placeholder-label">VIDEO EMBED HERE</span>
          </div>
          <div class="video-info">
            <div class="video-title">IG Reels Pack — Creator Kit</div>
            <div class="video-meta">
              <span>⏱ 0:30</span>
              <span>🎨 Trendy</span>
              <span>📅 2024</span>
            </div>
          </div>
        </div>

        <div class="video-card">
          <div class="video-placeholder" style="background:linear-gradient(135deg,rgba(251,191,36,0.1),rgba(236,72,153,0.15))">
            <span class="video-tag">Ad Film</span>
            <div class="play-btn" style="background:linear-gradient(135deg,#fbbf24,#ec4899)">▶</div>
            <span class="placeholder-label">VIDEO EMBED HERE</span>
          </div>
          <div class="video-info">
            <div class="video-title">Sales Ad — FitFuel Brand</div>
            <div class="video-meta">
              <span>⏱ 1:30</span>
              <span>🎨 Bold</span>
              <span>📅 2024</span>
            </div>
          </div>
        </div>

      </div>
    </div>

    <div class="scroll-controls">
      <button class="scroll-btn" onclick="scrollTrack(-340)">←</button>
      <button class="scroll-btn" onclick="scrollTrack(340)">→</button>
    </div>
  </section>

  <div class="divider"></div>

  <!-- DESIGNS / CAROUSEL -->
  <section id="designs">
    <div class="designs-header">
      <div class="section-label">— Design Work</div>
      <h2 class="section-title">Thumbnail &amp; <span>Carousel</span> Designs</h2>
      <p class="section-sub">Eye-catching visuals crafted for maximum scroll-stopping impact.</p>
    </div>

    <div class="carousel-outer">
      <div class="carousel-track" id="carouselTrack">
        <div class="design-card dc-1">
          <div class="design-bg">Design 01</div>
          <div class="design-overlay">
            <div class="design-overlay-title">Thumbnail Series</div>
            <div class="design-overlay-tag">YouTube · 2025</div>
          </div>
        </div>
        <div class="design-card dc-2">
          <div class="design-bg">Design 02</div>
          <div class="design-overlay">
            <div class="design-overlay-title">Instagram Carousel</div>
            <div class="design-overlay-tag">Social · 2025</div>
          </div>
        </div>
        <div class="design-card dc-3">
          <div class="design-bg">Design 03</div>
          <div class="design-overlay">
            <div class="design-overlay-title">Brand Kit Pack</div>
            <div class="design-overlay-tag">Branding · 2024</div>
          </div>
        </div>
        <div class="design-card dc-4">
          <div class="design-bg">Design 04</div>
          <div class="design-overlay">
            <div class="design-overlay-title">Ad Creative Set</div>
            <div class="design-overlay-tag">Ads · 2024</div>
          </div>
        </div>
        <div class="design-card dc-5">
          <div class="design-bg">Design 05</div>
          <div class="design-overlay">
            <div class="design-overlay-title">Story Template</div>
            <div class="design-overlay-tag">Social · 2024</div>
          </div>
        </div>
        <div class="design-card dc-6">
          <div class="design-bg">Design 06</div>
          <div class="design-overlay">
            <div class="design-overlay-title">Podcast Cover Art</div>
            <div class="design-overlay-tag">Branding · 2025</div>
          </div>
        </div>
      </div>
    </div>

    <div class="carousel-nav">
      <button class="c-btn" id="cPrev">←</button>
      <div class="carousel-dots" id="carouselDots"></div>
      <button class="c-btn" id="cNext">→</button>
    </div>
  </section>

  <div class="divider"></div>

  <!-- ABOUT -->
  <section id="about">
    <div class="about-grid">
      <div class="about-visual">
        <div class="avatar-frame">
          🎬
          <div class="about-float-card">
            <div class="stat-num">3+</div>
            <div class="stat-label">Years crafting stories</div>
          </div>
        </div>
      </div>

      <div class="about-text">
        <div class="section-label">— About Me</div>
        <h2 class="section-title">The Editor<br>Behind <span>the Frame</span></h2>
        <p class="about-desc">
          Hey! I'm a passionate video editor and content creator with 3+ years of experience helping brands and creators tell their stories through compelling visuals. I specialize in fast-paced social media content, cinematic brand films, and high-converting ad creatives.
          <br><br>
          From raw footage to polished film — I obsess over every cut, color grade, and sound detail to make sure the final product hits exactly right.
        </p>

        <div class="skills-grid">
          <div class="skill-pill"><span class="skill-dot"></span>Adobe Premiere Pro</div>
          <div class="skill-pill"><span class="skill-dot"></span>After Effects</div>
          <div class="skill-pill"><span class="skill-dot"></span>DaVinci Resolve</div>
          <div class="skill-pill"><span class="skill-dot"></span>Motion Graphics</div>
          <div class="skill-pill"><span class="skill-dot"></span>Color Grading</div>
          <div class="skill-pill"><span class="skill-dot"></span>Sound Design</div>
        </div>

        <div class="social-links">
          <a class="social-link" href="#">Instagram</a>
          <a class="social-link" href="#">YouTube</a>
          <a class="social-link" href="#">LinkedIn</a>
          <a class="social-link" href="#">Behance</a>
        </div>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <div class="glow-c"></div>
    <div class="section-label" style="display:block;text-align:center">— Let's Work Together</div>
    <h2 class="contact-title">Ready to <span style="background:linear-gradient(90deg,var(--violet),var(--pink));-webkit-background-clip:text;-webkit-text-fill-color:transparent">Elevate</span><br>Your Content?</h2>
    <p class="contact-sub">Got a project in mind? Drop me a message and let's create something unforgettable together.</p>
    <a class="contact-email" href="mailto:hello@youremail.com">hello@youremail.com</a>
    <br>
    <button class="btn-primary" style="font-size:1rem;padding:1rem 2.5rem" onclick="window.location.href='mailto:hello@youremail.com'">Send a Message →</button>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="footer-logo">✦ EDITS</div>
    <p>© 2025 Your Name. All rights reserved.</p>
    <div class="social-links">
      <a class="social-link" href="#">IG</a>
      <a class="social-link" href="#">YT</a>
      <a class="social-link" href="#">LN</a>
    </div>
  </footer>

  <script>
    // Custom Cursor
    const cursor = document.getElementById('cursor');
    const ring = document.getElementById('cursorRing');
    let mx = 0, my = 0, rx = 0, ry = 0;
    document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });
    (function animate() {
      rx += (mx - rx) * 0.12; ry += (my - ry) * 0.12;
      cursor.style.left = mx + 'px'; cursor.style.top = my + 'px';
      ring.style.left = rx + 'px'; ring.style.top = ry + 'px';
      requestAnimationFrame(animate);
    })();

    // Video scroll
    const videoTrack = document.getElementById('videoTrack');
    function scrollTrack(amount) { videoTrack.scrollBy({ left: amount, behavior: 'smooth' }); }

    // Carousel
    const carouselTrack = document.getElementById('carouselTrack');
    const dotsContainer = document.getElementById('carouselDots');
    const cards = carouselTrack.querySelectorAll('.design-card');
    const perView = () => window.innerWidth > 900 ? 3 : window.innerWidth > 600 ? 2 : 1;
    let currentSlide = 0;
    const totalSlides = () => Math.ceil(cards.length / perView());

    function buildDots() {
      dotsContainer.innerHTML = '';
      for (let i = 0; i < totalSlides(); i++) {
        const d = document.createElement('div');
        d.className = 'dot' + (i === currentSlide ? ' active' : '');
        d.onclick = () => goTo(i);
        dotsContainer.appendChild(d);
      }
    }

    function goTo(n) {
      currentSlide = (n + totalSlides()) % totalSlides();
      const cardW = cards[0].offsetWidth + 19.2;
      carouselTrack.style.transform = `translateX(-${currentSlide * perView() * cardW}px)`;
      buildDots();
    }

    document.getElementById('cPrev').onclick = () => goTo(currentSlide - 1);
    document.getElementById('cNext').onclick = () => goTo(currentSlide + 1);
    buildDots();
    window.addEventListener('resize', () => { currentSlide = 0; goTo(0); });

    // Scroll reveal
    const revealEls = document.querySelectorAll('section');
    const observer = new IntersectionObserver(entries => {
      entries.forEach(e => { if (e.isIntersecting) e.target.style.opacity = 1; });
    }, { threshold: 0.08 });
    revealEls.forEach(el => { el.style.opacity = 0; el.style.transition = 'opacity 0.7s ease'; observer.observe(el); });
  </script>
</body>
</html>
