<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Take Tree Organization — Italian open-source community for projects, research and development. ReVIctory: GTA VI native Windows x64 recompilation.">
  <meta name="theme-color" content="#0a0a0a">
  <title>Take Tree Organization | ReVIctory — GTA VI Recompiled</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=Space+Grotesk:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #050505;
      --bg-elevated: #0d0d0d;
      --fg: #f0f0f0;
      --fg-muted: #8a8a8a;
      --accent: #e10600;
      --accent-glow: #ff1a1a;
      --accent-dim: #8b0400;
      --neon-cyan: #00f3ff;
      --neon-purple: #b84dff;
      --neon-green: #39ff14;
      --card: #111111;
      --card-border: #1f1f1f;
      --border: #2a2a2a;
      --input-bg: #0f0f0f;
      --shadow: 0 0 40px rgba(225, 6, 0, 0.15);
      --shadow-strong: 0 0 80px rgba(225, 6, 0, 0.3);
      --radius: 12px;
      --radius-sm: 8px;
      --transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
      --font-display: 'Rajdhani', sans-serif;
      --font-ui: 'Space Grotesk', sans-serif;
    }

    @media (prefers-color-scheme: light) {
      :root {
        --bg: #fafafa;
        --bg-elevated: #ffffff;
        --fg: #1a1a1a;
        --fg-muted: #666666;
        --accent: #c00000;
        --accent-glow: #e10600;
        --card: #ffffff;
        --card-border: #e5e5e5;
        --border: #d0d0d0;
        --input-bg: #f5f5f5;
        --shadow: 0 0 40px rgba(192, 0, 0, 0.1);
      }
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: var(--font-ui);
      background: var(--bg);
      color: var(--fg);
      line-height: 1.6;
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Background atmosphere */
    .atmosphere {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }
    .atmosphere::before {
      content: '';
      position: absolute;
      top: -50%;
      left: -50%;
      width: 200%;
      height: 200%;
      background: 
        radial-gradient(ellipse 80% 50% at 50% 0%, rgba(225, 6, 0, 0.08) 0%, transparent 70%),
        radial-gradient(ellipse 60% 40% at 80% 100%, rgba(184, 77, 255, 0.05) 0%, transparent 60%),
        radial-gradient(ellipse 50% 30% at 10% 80%, rgba(0, 243, 255, 0.04) 0%, transparent 50%);
      animation: atmosphereShift 20s ease-in-out infinite;
    }
    .atmosphere::after {
      content: '';
      position: absolute;
      inset: 0;
      background-image: 
        radial-gradient(1px 1px at 20px 30px, rgba(225, 6, 0, 0.3), transparent),
        radial-gradient(1px 1px at 40px 70px, rgba(0, 243, 255, 0.2), transparent),
        radial-gradient(1px 1px at 90px 40px, rgba(184, 77, 255, 0.2), transparent),
        radial-gradient(1px 1px at 130px 80px, rgba(225, 6, 0, 0.15), transparent);
      background-size: 200px 100px;
      opacity: 0.4;
      animation: particleFloat 30s linear infinite;
    }
    @keyframes atmosphereShift {
      0%, 100% { transform: translate(0, 0) rotate(0deg); }
      25% { transform: translate(-2%, 1%) rotate(0.5deg); }
      50% { transform: translate(1%, -1%) rotate(-0.3deg); }
      75% { transform: translate(-1%, -2%) rotate(0.2deg); }
    }
    @keyframes particleFloat {
      0% { transform: translateY(0); }
      100% { transform: translateY(-100px); }
    }

    /* Scanlines overlay */
    .scanlines {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 1;
      background: repeating-linear-gradient(
        0deg,
        transparent,
        transparent 2px,
        rgba(0, 0, 0, 0.08) 2px,
        rgba(0, 0, 0, 0.08) 4px
      );
      opacity: 0.3;
      animation: scanlineFlicker 8s ease-in-out infinite;
    }
    @keyframes scanlineFlicker {
      0%, 100% { opacity: 0.3; }
      50% { opacity: 0.15; }
    }

    /* Glitch text effect */
    .glitch {
      position: relative;
      display: inline-block;
    }
    .glitch::before,
    .glitch::after {
      content: attr(data-text);
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      clip: rect(0, 0, 0, 0);
    }
    .glitch::before {
      color: var(--neon-cyan);
      animation: glitch-1 2.5s infinite linear alternate-reverse;
    }
    .glitch::after {
      color: var(--neon-purple);
      animation: glitch-2 3s infinite linear alternate-reverse;
    }
    @keyframes glitch-1 {
      0%, 100% { clip: rect(42px, 9999px, 44px, 0); transform: translate(-2px, 0); }
      20% { clip: rect(12px, 9999px, 16px, 0); transform: translate(2px, 0); }
      40% { clip: rect(68px, 9999px, 72px, 0); transform: translate(-1px, 0); }
      60% { clip: rect(30px, 9999px, 34px, 0); transform: translate(1px, 0); }
      80% { clip: rect(85px, 9999px, 89px, 0); transform: translate(-2px, 0); }
    }
    @keyframes glitch-2 {
      0%, 100% { clip: rect(18px, 9999px, 22px, 0); transform: translate(2px, 0); }
      20% { clip: rect(55px, 9999px, 59px, 0); transform: translate(-2px, 0); }
      40% { clip: rect(8px, 9999px, 12px, 0); transform: translate(1px, 0); }
      60% { clip: rect(70px, 9999px, 74px, 0); transform: translate(-1px, 0); }
      80% { clip: rect(92px, 9999px, 96px, 0); transform: translate(2px, 0); }
    }

    /* Layout */
    .container {
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 24px;
      position: relative;
      z-index: 2;
    }

    /* Header / Hero */
    header {
      position: relative;
      padding: 60px 0 40px;
      border-bottom: 1px solid var(--border);
    }
    .hero {
      display: grid;
      gap: 32px;
      text-align: center;
    }
    .logo-wrap {
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      gap: 16px;
    }
    .logo {
      width: 140px;
      height: 140px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid transparent;
      background: linear-gradient(var(--card), var(--card)) padding-box,
                  linear-gradient(135deg, var(--accent), var(--neon-purple), var(--neon-cyan)) border-box;
      box-shadow: 
        0 0 0 1px var(--card-border),
        var(--shadow),
        inset 0 0 40px rgba(225, 6, 0, 0.1);
      animation: logoPulse 4s ease-in-out infinite;
      transition: transform var(--transition), box-shadow var(--transition);
    }
    .logo:hover {
      transform: scale(1.05) rotate(2deg);
      box-shadow: 
        0 0 0 1px var(--card-border),
        var(--shadow-strong),
        inset 0 0 60px rgba(225, 6, 0, 0.15);
    }
    @keyframes logoPulse {
      0%, 100% { box-shadow: 0 0 0 1px var(--card-border), var(--shadow), inset 0 0 40px rgba(225, 6, 0, 0.1); }
      50% { box-shadow: 0 0 0 1px var(--card-border), var(--shadow-strong), inset 0 0 60px rgba(225, 6, 0, 0.15); }
    }
    .logo-badge {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: clamp(1.1rem, 3vw, 1.5rem);
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--accent);
      text-shadow: 0 0 20px var(--accent-glow), 0 0 40px var(--accent-glow);
      animation: badgeFlicker 3s ease-in-out infinite;
    }
    @keyframes badgeFlicker {
      0%, 100% { opacity: 1; text-shadow: 0 0 20px var(--accent-glow), 0 0 40px var(--accent-glow); }
      50% { opacity: 0.7; text-shadow: 0 0 10px var(--accent-glow), 0 0 20px var(--accent-glow); }
    }

    .hero-title {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: clamp(2.5rem, 6vw, 4.5rem);
      line-height: 1.1;
      letter-spacing: -0.02em;
      background: linear-gradient(135deg, var(--fg) 0%, var(--accent) 50%, var(--neon-cyan) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    .hero-title .accent { color: var(--accent); -webkit-text-fill-color: var(--accent); }
    .hero-subtitle {
      font-size: clamp(1rem, 2.5vw, 1.25rem);
      color: var(--fg-muted);
      max-width: 600px;
      margin: 0 auto;
      font-weight: 300;
    }

    /* CTA Buttons */
    .cta-group {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      justify-content: center;
      margin-top: 8px;
    }
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 16px 32px;
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.95rem;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      text-decoration: none;
      border-radius: var(--radius-sm);
      border: 2px solid transparent;
      cursor: pointer;
      transition: all var(--transition);
      position: relative;
      overflow: hidden;
    }
    .btn::before {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(135deg, transparent 0%, rgba(255,255,255,0.1) 50%, transparent 100%);
      transform: translateX(-100%);
      transition: transform 0.5s ease;
    }
    .btn:hover::before { transform: translateX(100%); }
    .btn-primary {
      background: linear-gradient(135deg, var(--accent) 0%, var(--accent-dim) 100%);
      color: #fff;
      box-shadow: 0 4px 24px rgba(225, 6, 0, 0.4), inset 0 1px 0 rgba(255,255,255,0.2);
    }
    .btn-primary:hover {
      box-shadow: 0 6px 32px rgba(225, 6, 0, 0.6), inset 0 1px 0 rgba(255,255,255,0.3);
      transform: translateY(-2px);
    }
    .btn-secondary {
      background: transparent;
      color: var(--fg);
      border-color: var(--border);
    }
    .btn-secondary:hover {
      border-color: var(--accent);
      color: var(--accent);
      box-shadow: 0 4px 24px rgba(225, 6, 0, 0.2);
      background: rgba(225, 6, 0, 0.05);
    }
    .btn-ghost {
      background: transparent;
      color: var(--fg-muted);
      border-color: transparent;
    }
    .btn-ghost:hover { color: var(--fg); background: var(--card); }

    /* Divider */
    .divider {
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--border), var(--accent), var(--border), transparent);
      margin: 40px 0;
      position: relative;
    }
    .divider::before {
      content: '';
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 60px;
      height: 2px;
      background: linear-gradient(90deg, var(--accent), var(--neon-cyan));
      border-radius: 2px;
      box-shadow: 0 0 20px var(--accent-glow);
    }

    /* Sections */
    section { padding: 60px 0; position: relative; }
    .section-header {
      text-align: center;
      margin-bottom: 48px;
    }
    .section-tag {
      display: inline-block;
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.75rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent);
      padding: 6px 16px;
      border: 1px solid var(--accent);
      border-radius: 100px;
      background: rgba(225, 6, 0, 0.1);
      margin-bottom: 16px;
    }
    .section-title {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: clamp(2rem, 4vw, 3rem);
      line-height: 1.2;
      letter-spacing: -0.01em;
    }
    .section-title span { color: var(--accent); }

    /* Feature Grid */
    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 24px;
    }
    .feature-card {
      background: var(--card);
      border: 1px solid var(--card-border);
      border-radius: var(--radius);
      padding: 32px;
      transition: all var(--transition);
      position: relative;
      overflow: hidden;
    }
    .feature-card::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 3px;
      background: linear-gradient(90deg, var(--accent), var(--neon-purple), var(--neon-cyan));
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.4s ease;
    }
    .feature-card:hover {
      border-color: var(--accent);
      box-shadow: var(--shadow);
      transform: translateY(-4px);
    }
    .feature-card:hover::before { transform: scaleX(1); }
    .feature-icon {
      width: 48px;
      height: 48px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 20px;
      background: linear-gradient(135deg, rgba(225, 6, 0, 0.2), rgba(184, 77, 255, 0.1));
      border: 1px solid rgba(225, 6, 0, 0.3);
    }
    .feature-icon svg { width: 24px; height: 24px; stroke: var(--accent); }
    .feature-title {
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 1.25rem;
      margin-bottom: 12px;
    }
    .feature-desc { color: var(--fg-muted); font-size: 0.95rem; line-height: 1.7; }

    /* Project Showcase - ReVIctory */
    .project-showcase {
      background: linear-gradient(180deg, transparent 0%, rgba(225, 6, 0, 0.03) 50%, transparent 100%);
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }
    .project-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 48px;
      align-items: start;
    }
    @media (max-width: 900px) {
      .project-grid { grid-template-columns: 1fr; gap: 32px; }
    }
    .project-media {
      position: relative;
      border-radius: var(--radius);
      overflow: hidden;
      border: 1px solid var(--card-border);
      background: var(--card);
      aspect-ratio: 16/9;
    }
    .project-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.6s ease;
    }
    .project-media:hover img { transform: scale(1.03); }
    .media-overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(180deg, transparent 40%, rgba(5,5,5,0.9) 100%);
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      padding: 24px;
      gap: 12px;
    }
    .badge-row { display: flex; flex-wrap: wrap; gap: 8px; }
    .badge {
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.7rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      padding: 6px 12px;
      border-radius: 6px;
      border: 1px solid;
    }
    .badge-red { color: var(--accent); border-color: var(--accent); background: rgba(225, 6, 0, 0.15); }
    .badge-amd { color: #ed1c24; border-color: #ed1c24; background: rgba(237, 28, 36, 0.15); }
    .badge-nvidia { color: #76b900; border-color: #76b900; background: rgba(118, 185, 0, 0.15); }
    .badge-dx { color: #0078d4; border-color: #0078d4; background: rgba(0, 120, 212, 0.15); }
    .badge-rust { color: #fff; border-color: #000; background: #000; }
    .badge-private { color: var(--accent); border-color: var(--accent); background: rgba(225, 6, 0, 0.15); }

    .project-content h2 {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: clamp(1.75rem, 3.5vw, 2.5rem);
      line-height: 1.2;
      margin-bottom: 16px;
    }
    .project-content .lead {
      font-size: 1.1rem;
      color: var(--fg-muted);
      margin-bottom: 24px;
      line-height: 1.8;
    }
    .project-content .lead strong { color: var(--fg); }
    .specs-table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 24px;
      font-size: 0.9rem;
    }
    .specs-table td {
      padding: 12px 16px;
      border-bottom: 1px solid var(--border);
    }
    .specs-table td:first-child {
      color: var(--fg-muted);
      font-weight: 500;
      width: 35%;
    }
    .specs-table td:last-child { color: var(--fg); }
    .specs-table tr:last-child td { border-bottom: none; }
    .specs-table tr:hover td { background: rgba(225, 6, 0, 0.03); }

    /* Tech Stack */
    .tech-stack {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 24px;
    }
    .tech-item {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 10px 16px;
      background: var(--card);
      border: 1px solid var(--card-border);
      border-radius: 8px;
      font-size: 0.85rem;
      font-weight: 500;
      color: var(--fg-muted);
      transition: all var(--transition);
    }
    .tech-item:hover {
      border-color: var(--accent);
      color: var(--accent);
      box-shadow: 0 0 20px rgba(225, 6, 0, 0.2);
    }
    .tech-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent);
      box-shadow: 0 0 8px var(--accent-glow);
      animation: dotPulse 2s ease-in-out infinite;
    }
    @keyframes dotPulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.5; transform: scale(0.8); }
    }

    /* Language Tabs */
    .lang-tabs {
      display: flex;
      justify-content: center;
      gap: 8px;
      margin-bottom: 32px;
      flex-wrap: wrap;
    }
    .lang-tab {
      padding: 10px 20px;
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 0.85rem;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      background: var(--card);
      border: 1px solid var(--card-border);
      border-radius: 8px;
      color: var(--fg-muted);
      cursor: pointer;
      transition: all var(--transition);
    }
    .lang-tab:hover { border-color: var(--accent); color: var(--accent); }
    .lang-tab.active {
      background: linear-gradient(135deg, var(--accent), var(--accent-dim));
      border-color: var(--accent);
      color: #fff;
      box-shadow: 0 4px 20px rgba(225, 6, 0, 0.4);
    }
    .lang-panel { display: none; animation: fadeIn 0.3s ease; }
    .lang-panel.active { display: block; }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .lang-panel h3 {
      font-family: var(--font-display);
      font-weight: 600;
      font-size: 1.25rem;
      margin-bottom: 16px;
      color: var(--accent);
    }
    .lang-panel p { color: var(--fg-muted); line-height: 1.8; }

    /* Footer */
    footer {
      padding: 48px 0 32px;
      border-top: 1px solid var(--border);
      text-align: center;
    }
    .footer-links {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 24px;
      margin-bottom: 24px;
    }
    .footer-links a {
      color: var(--fg-muted);
      text-decoration: none;
      font-size: 0.9rem;
      transition: color var(--transition);
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .footer-links a:hover { color: var(--accent); }
    .copyright {
      color: var(--fg-muted);
      font-size: 0.85rem;
    }
    .copyright a { color: var(--accent); text-decoration: none; }
    .copyright a:hover { text-decoration: underline; }

    /* Reduced motion */
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
      }
    }

    /* Focus styles */
    a:focus-visible, button:focus-visible, .lang-tab:focus-visible {
      outline: 2px solid var(--neon-cyan);
      outline-offset: 3px;
    }

    /* Terminal aesthetic code block */
    .terminal {
      background: #0a0a0a;
      border: 1px solid var(--card-border);
      border-radius: var(--radius);
      overflow: hidden;
      font-family: 'JetBrains Mono', 'Fira Code', monospace;
      font-size: 0.85rem;
      line-height: 1.7;
    }
    .terminal-header {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 12px 16px;
      background: var(--card);
      border-bottom: 1px solid var(--card-border);
    }
    .terminal-dot {
      width: 12px; height: 12px; border-radius: 50%;
    }
    .dot-red { background: #ff5f56; }
    .dot-yellow { background: #ffbd2e; }
    .dot-green { background: #27c93f; }
    .terminal-body { padding: 16px; color: #00ff88; }
    .terminal-line { margin: 4px 0; }
    .terminal-prompt { color: var(--neon-cyan); }
    .terminal-cmd { color: var(--neon-green); }
    .terminal-output { color: var(--fg-muted); }
  </style>
</head>
<body>
  <div class="atmosphere" aria-hidden="true"></div>
  <div class="scanlines" aria-hidden="true"></div>

  <main class="container">
    <!-- Header / Hero -->
    <header>
      <div class="hero">
        <div class="logo-wrap">
          <img src="Logo.jpg" alt="Take Tree Organization Logo" class="logo" loading="eager">
          <span class="logo-badge">Take Tree Organization</span>
        </div>
        <h1 class="hero-title">
          <span class="glitch" data-text="ReVIctory">ReVIctory</span>
          <br>
          <span class="accent" style="font-size: 0.5em; font-weight: 500; letter-spacing: 0.1em;">GTA VI — Native Windows x64 Recompilation</span>
        </h1>
        <p class="hero-subtitle">Built from the Xbox Series version. One DirectX 12 renderer. AMD RDNA & NVIDIA RTX — both first-class.</p>
        <div class="cta-group">
          <a href="https://github.com/orgs/Take-Tree-Organization/repositories" class="btn btn-primary" target="_blank" rel="noopener">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/></svg>
            View Repositories
          </a>
          <a href="https://discord.com/channels/1377348650262335498/1576753339557740624" class="btn btn-secondary" target="_blank" rel="noopener">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M20.317 4.37a19.791 19.791 0 0 0-4.885-1.515.074.074 0 0 0-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 0 0-5.487 0 12.64 12.64 0 0 0-.617-1.25.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.675 4.37a.07.07 0 0 0-.032.027C.533 9.046-.32 13.58.099 18.057a.083.083 0 0 0 .031.057 19.9 19.9 0 0 0 5.992 3.03.078.078 0 0 0 .084-.028 14.09 14.09 0 0 0 1.226-1.994.076.076 0 0 0-.041-.106 13.107 13.107 0 0 1-1.872-.892.077.077 0 0 1-.007-.128 10.2 10.2 0 0 0 .372-.292.074.074 0 0 1 .077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 0 1 .078.01c.12.098.246.198.373.292a.077.077 0 0 1-.006.127 12.299 12.299 0 0 1-1.873.892.077.077 0 0 0-.041.107c.36.645.745 1.255 1.227 1.993a.076.076 0 0 0 .084.028 19.839 19.839 0 0 0 6.002-3.03.077.077 0 0 0 .032-.054c.418-4.486-.427-9.017-3.573-13.66a.061.061 0 0 0-.031-.03zM8.02 15.33c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.956-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.956 2.418-2.157 2.418zm7.975 0c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.956-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.946 2.418-2.157 2.418z"/></svg>
            Join Discord
          </a>
          <a href="https://taketree.org" class="btn btn-ghost" target="_blank" rel="noopener">Visit Site</a>
        </div>
      </div>
    </header>

    <div class="divider" aria-hidden="true"></div>

    <!-- About Section -->
    <section>
      <div class="section-header">
        <span class="section-tag">About</span>
        <h2 class="section-title">A private space for developers to talk about <span>one thing</span> — and do it properly</h2>
      </div>
      <div class="features">
        <article class="feature-card">
          <div class="feature-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8"/><path d="M12 17v4"/></svg>
          </div>
          <h3 class="feature-title">Private by Design</h3>
          <p class="feature-desc">No paywalls. No noise. No hundred servers fighting for your attention. Just one focused community, built from the ground up.</p>
        </article>
        <article class="feature-card">
          <div class="feature-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
          </div>
          <h3 class="feature-title">One Topic Only</h3>
          <p class="feature-desc">Laser-focused development. One community, one mission: recompile GTA VI for PC — properly.</p>
        </article>
        <article class="feature-card">
          <div class="feature-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
          </div>
          <h3 class="feature-title">Real-time</h3>
          <p class="feature-desc">Live collaboration, instant feedback, direct access to the developers building ReVIctory.</p>
        </article>
      </div>
    </section>

    <div class="divider" aria-hidden="true"></div>

    <!-- ReVIctory Project Showcase -->
    <section class="project-showcase">
      <div class="section-header">
        <span class="section-tag">Project</span>
        <h2 class="section-title">GTA VI, <span>recompiled</span> for the PC</h2>
      </div>
      <div class="project-grid">
        <div class="project-media">
          <img src="Take Tree Organization_ Notte Urbana.png" alt="ReVIctory — GTA VI Night City" loading="lazy">
          <div class="media-overlay">
            <div class="badge-row">
              <span class="badge badge-red">GTA VI</span>
              <span class="badge badge-red">ReVIctory</span>
              <span class="badge badge-amd">AMD RDNA 2/3/4</span>
              <span class="badge badge-nvidia">NVIDIA RTX 20/30/40/50</span>
              <span class="badge badge-dx">DirectX 12</span>
              <span class="badge badge-rust">Rust 2024</span>
              <span class="badge badge-private">Private</span>
            </div>
          </div>
        </div>
        <div class="project-content">
          <h2>ReVIctory-hybrid2391</h2>
          <p class="lead">
            A native Windows x64 recompilation of <strong>Grand Theft Auto VI</strong>, built from the Xbox Series version. 
            The same DirectX 12 renderer carries <strong>AMD FSR 3.1/4</strong> and <strong>NVIDIA DLSS Super Resolution</strong>, 
            with DLSS Frame Generation on RTX 40+, DLSS Multi Frame Generation 2x/3x/4x on RTX 50, 
            and FSR 3.1 Frame Generation on RTX 20/30 — vendor-specific shader lowering and memory/streaming strategies applied automatically.
          </p>
          <table class="specs-table" aria-label="ReVIctory Technical Specifications">
            <tbody>
              <tr><td>Platform</td><td>Windows 10/11 x64 · DirectX 12 (Shader Model 6.6 + Mesh Shaders)</td></tr>
              <tr><td>GPUs</td><td>AMD RDNA 2/3/4 · NVIDIA RTX 20/30/40/50 (12 GB+ VRAM recommended)</td></tr>
              <tr><td>Upscaling</td><td>AMD FSR 3.1 / FSR 4 · NVIDIA DLSS Super Resolution</td></tr>
              <tr><td>Frame Generation</td><td>AMD FSR FG · DLSS FG 2x (RTX 40) · DLSS MFG 2x/3x/4x (RTX 50) · FSR 3.1 FG on RTX 20/30</td></tr>
              <tr><td>Input</td><td>XInput controllers · keyboard + mouse stand-in · in-game overlay</td></tr>
              <tr><td>Console Profiles</td><td>Xbox Series X · Xbox Series S</td></tr>
              <tr><td>Access</td><td>Private — Take Tree Organization developers only</td></tr>
            </tbody>
          </table>
          <p style="margin-top: 16px; color: var(--fg-muted); font-size: 0.85rem;">
            <em>Development is private: only the organization's developers can work on it. Repository access is restricted to organization members.</em>
          </p>
          <div class="tech-stack" aria-label="Technology Stack">
            <span class="tech-item"><span class="tech-dot"></span>DirectX 12</span>
            <span class="tech-item"><span class="tech-dot"></span>Rust 2024</span>
            <span class="tech-item"><span class="tech-dot"></span>Shader Model 6.6</span>
            <span class="tech-item"><span class="tech-dot"></span>Mesh Shaders</span>
            <span class="tech-item"><span class="tech-dot"></span>FSR 3.1/4</span>
            <span class="tech-item"><span class="tech-dot"></span>DLSS SR/FG/MFG</span>
            <span class="tech-item"><span class="tech-dot"></span>XInput</span>
          </div>
        </div>
      </div>
    </section>

    <div class="divider" aria-hidden="true"></div>

    <!-- Multilingual Content -->
    <section>
      <div class="section-header">
        <span class="section-tag">Documentation</span>
        <h2 class="section-title">Multilingual <span>Overview</span></h2>
      </div>
      <div class="lang-tabs" role="tablist" aria-label="Language selection">
        <button class="lang-tab active" role="tab" aria-selected="true" aria-controls="panel-en" id="tab-en">🇬🇧 English</button>
        <button class="lang-tab" role="tab" aria-selected="false" aria-controls="panel-it" id="tab-it">🇮🇹 Italiano</button>
        <button class="lang-tab" role="tab" aria-selected="false" aria-controls="panel-pl" id="tab-pl">🇵🇱 Polski</button>
      </div>
      <div class="lang-panel active" id="panel-en" role="tabpanel" aria-labelledby="tab-en">
        <h3>Take Tree Organization</h3>
        <p>Take Tree Organization is an Italian open-source community for projects, research and development: a shared space for people who want to build software, learn and grow together.</p>
        <h3 style="margin-top: 20px;">ReVIctory-hybrid2391</h3>
        <p>ReVIctory-hybrid2391 is a native Windows x64 recompilation of Grand Theft Auto VI, built from the Xbox Series version. The same DirectX 12 renderer supports AMD RDNA and NVIDIA RTX: AMD FSR 3.1/4, NVIDIA DLSS Super Resolution, DLSS Frame Generation on RTX 40+, DLSS Multi Frame Generation 2x/3x/4x on RTX 50 and FSR 3.1 Frame Generation on RTX 20/30, with vendor-specific shaders, memory and streaming. XInput controllers, keyboard and mouse are supported. Internal development reserved for the organization's developers.</p>
      </div>
      <div class="lang-panel" id="panel-it" role="tabpanel" aria-labelledby="tab-it" hidden>
        <h3>Take Tree Organization</h3>
        <p>Take Tree Organization è una community italiana open source dedicata a progetti, ricerca e sviluppo: uno spazio condiviso per chi vuole costruire software, imparare e crescere insieme.</p>
        <h3 style="margin-top: 20px;">ReVIctory-hybrid2391</h3>
        <p>ReVIctory-hybrid2391 è una recompilazione nativa per Windows x64 di Grand Theft Auto VI, costruita dalla versione Xbox Series. Lo stesso renderer DirectX 12 supporta AMD RDNA e NVIDIA RTX: AMD FSR 3.1/4, NVIDIA DLSS Super Resolution, DLSS Frame Generation su RTX 40+, DLSS Multi Frame Generation 2x/3x/4x su RTX 50 e FSR 3.1 Frame Generation su RTX 20/30, con shader, memoria e streaming dedicati a ogni vendor. Supporta controller XInput, tastiera e mouse. Sviluppo interno riservato ai developer dell'organizzazione.</p>
      </div>
      <div class="lang-panel" id="panel-pl" role="tabpanel" aria-labelledby="tab-pl" hidden>
        <h3>Take Tree Organization</h3>
        <p>Take Tree Organization to włoska społeczność open source zajmująca się projektami, badaniami i rozwojem: wspólna przestrzeń dla ludzi, którzy chcą tworzyć oprogramowanie, uczyć się i rozwijać razem.</p>
        <h3 style="margin-top: 20px;">ReVIctory-hybrid2391</h3>
        <p>ReVIctory-hybrid2391 to natywna rekompilacja Grand Theft Auto VI dla Windows x64, oparta na wersji Xbox Series. Ten sam renderer DirectX 12 obsługuje AMD RDNA i NVIDIA RTX: AMD FSR 3.1/4, NVIDIA DLSS Super Resolution, DLSS Frame Generation na RTX 40+, DLSS Multi Frame Generation 2x/3x/4x na RTX 50 oraz FSR 3.1 Frame Generation na RTX 20/30, z dedykowanymi shaderami, pamięcią i streamingiem. Obsługuje kontrolery XInput, klawiaturę i mysz. Rozwój wewnętrzny zarezerwowany dla deweloperów organizacji.</p>
      </div>
    </section>

    <div class="divider" aria-hidden="true"></div>

    <!-- Terminal Demo -->
    <section>
      <div class="section-header">
        <span class="section-tag">Runtime</span>
        <h2 class="section-title">Terminal <span>Output</span></h2>
      </div>
      <div class="terminal" style="max-width: 800px; margin: 0 auto;">
        <div class="terminal-header">
          <div class="terminal-dot dot-red" aria-hidden="true"></div>
          <div class="terminal-dot dot-yellow" aria-hidden="true"></div>
          <div class="terminal-dot dot-green" aria-hidden="true"></div>
          <span style="margin-left: 8px; color: var(--fg-muted); font-size: 0.8rem; font-family: var(--font-ui);">ReVIctory-hybrid2391 — dx12-renderer</span>
        </div>
        <div class="terminal-body">
          <div class="terminal-line"><span class="terminal-prompt">[reVIctory@hybrid2391 ~]$</span> <span class="terminal-cmd">./revictory --profile=series-x --upscale=dlss-sr --fg=dlss-fg-2x</span></div>
          <div class="terminal-line"><span class="terminal-output">[INFO]  Loading Xbox Series X profile...</span></div>
          <div class="terminal-line"><span class="terminal-output">[INFO]  DirectX 12 device created: NVIDIA GeForce RTX 4090 (24 GB)</span></div>
          <div class="terminal-line"><span class="terminal-output">[INFO]  Shader Model 6.6 + Mesh Shaders: ENABLED</span></div>
          <div class="terminal-line"><span class="terminal-output">[INFO]  DLSS Super Resolution: Quality mode (1440p → 4K)</span></div>
          <div class="terminal-line"><span class="terminal-output">[INFO]  DLSS Frame Generation 2x: ACTIVE</span></div>
          <div class="terminal-line"><span class="terminal-output">[INFO]  ReVIctory runtime initialized — 120 FPS target</span></div>
          <div class="terminal-line"><span class="terminal-prompt">[reVIctory@hybrid2391 ~]$</span> <span class="terminal-cmd">_</span></div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <div class="footer-links">
        <a href="https://github.com/orgs/Take-Tree-Organization/repositories" target="_blank" rel="noopener">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/></svg>
          Repositories
        </a>
        <a href="https://github.com/orgs/Take-Tree-Organization/people" target="_blank" rel="noopener">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/></svg>
          Members
        </a>
        <a href="https://discord.com/channels/1377348650262335498/1576753339557740624" target="_blank" rel="noopener">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M20.317 4.37a19.791 19.791 0 0 0-4.885-1.515.074.074 0 0 0-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 0 0-5.487 0 12.64 12.64 0 0 0-.617-1.25.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.675 4.37a.07.07 0 0 0-.032.027C.533 9.046-.32 13.58.099 18.057a.083.083 0 0 0 .031.057 19.9 19.9 0 0 0 5.992 3.03.078.078 0 0 0 .084-.028 14.09 14.09 0 0 0 1.226-1.994.076.076 0 0 0-.041-.106 13.107 13.107 0 0 1-1.872-.892.077.077 0 0 1-.007-.128 10.2 10.2 0 0 0 .372-.292.074.074 0 0 1 .077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 0 1 .078.01c.12.098.246.198.373.292a.077.077 0 0 1-.006.127 12.299 12.299 0 0 1-1.873.892.077.077 0 0 0-.041.107c.36.645.745 1.255 1.227 1.993a.076.076 0 0 0 .084.028 19.839 19.839 0 0 0 6.002-3.03.077.077 0 0 0 .032-.054c.418-4.486-.427-9.017-3.573-13.66a.061.061 0 0 0-.031-.03zM8.02 15.33c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.956-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.956 2.418-2.157 2.418zm7.975 0c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.956-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.946 2.418-2.157 2.418z"/></svg>
          Discord
        </a>
        <a href="https://github.com/Take-Tree-Organization/.github/issues" target="_blank" rel="noopener">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 15h-2v-2h2v2zm0-4h-2V7h2v6z"/></svg>
          Issues
        </a>
      </div>
      <p class="copyright">
        Resources · Research · Education — projects for developers who want to learn and build.<br>
        © Take Tree Organization · <a href="https://taketree.org" target="_blank" rel="noopener">taketree.org</a> · Italy
      </p>
    </div>
  </footer>

  <script>
    // Language tabs
    const tabs = document.querySelectorAll('.lang-tab');
    const panels = document.querySelectorAll('.lang-panel');
    
    tabs.forEach(tab => {
      tab.addEventListener('click', () => {
        const target = tab.getAttribute('aria-controls');
        
        tabs.forEach(t => {
          t.classList.remove('active');
          t.setAttribute('aria-selected', 'false');
        });
        panels.forEach(p => {
          p.classList.remove('active');
          p.hidden = true;
        });
        
        tab.classList.add('active');
        tab.setAttribute('aria-selected', 'true');
        document.getElementById(target).classList.add('active');
        document.getElementById(target).hidden = false;
      });
      
      tab.addEventListener('keydown', (e) => {
        if (e.key === 'Enter' || e.key === ' ') {
          e.preventDefault();
          tab.click();
        }
      });
    });

    // Parallax on mouse move (subtle)
    const atmosphere = document.querySelector('.atmosphere');
    let rafId = null;
    document.addEventListener('mousemove', (e) => {
      if (rafId) return;
      rafId = requestAnimationFrame(() => {
        const x = (e.clientX / window.innerWidth - 0.5) * 2;
        const y = (e.clientY / window.innerHeight - 0.5) * 2;
        atmosphere.style.transform = `translate(${x * 15}px, ${y * 10}px)`;
        rafId = null;
      });
    });

    // Intersection Observer for scroll animations
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.style.animationPlayState = 'running';
        }
      });
    }, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });

    document.querySelectorAll('.feature-card, .project-media, .project-content, .lang-panel, .terminal').forEach(el => {
      el.style.opacity = '0';
      el.style.transform = 'translateY(20px)';
      el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
      observer.observe(el);
    });

    observer.observe(document.querySelector('.hero'));
    
    const heroObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.querySelectorAll('.logo, .hero-title, .hero-subtitle, .cta-group').forEach((el, i) => {
            setTimeout(() => {
              el.style.opacity = '1';
              el.style.transform = 'translateY(0)';
            }, i * 100);
          });
        }
      });
    }, { threshold: 0.3 });
    
    const hero = document.querySelector('.hero');
    hero.style.opacity = '0';
    heroObserver.observe(hero);
    hero.querySelectorAll('.logo, .hero-title, .hero-subtitle, .cta-group').forEach(el => {
      el.style.opacity = '0';
      el.style.transform = 'translateY(20px)';
      el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
    });

    // Reveal on scroll
    const revealObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.style.opacity = '1';
          entry.target.style.transform = 'translateY(0)';
        }
      });
    }, { threshold: 0.1 });

    document.querySelectorAll('section').forEach(section => {
      revealObserver.observe(section);
    });
  </script>
</body>
</html>
