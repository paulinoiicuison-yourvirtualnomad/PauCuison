<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Paulino Cuison — Executive Virtual Assistant</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --navy: #0B1120;
    --navy-mid: #152035;
    --navy-soft: #1E2F4A;
    --gold: #C9A84C;
    --gold-light: #E8C97A;
    --gold-pale: #F5E9C8;
    --cream: #F8F4EC;
    --white: #FFFFFF;
    --text-muted: #8A99B0;
    --text-body: #D0D8E8;
    --border: rgba(201,168,76,0.18);
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--navy);
    color: var(--text-body);
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 1.25rem 4rem;
    background: rgba(11,17,32,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 0.5px solid var(--border);
  }
  .nav-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.25rem;
    font-weight: 600;
    color: var(--gold);
    letter-spacing: 0.08em;
    text-transform: uppercase;
    text-decoration: none;
  }
  .nav-links { display: flex; gap: 2.5rem; list-style: none; }
  .nav-links a {
    color: var(--text-muted);
    text-decoration: none;
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    font-weight: 400;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--gold-light); }
  .nav-cta {
    background: transparent;
    border: 0.5px solid var(--gold);
    color: var(--gold);
    padding: 0.55rem 1.5rem;
    font-size: 0.75rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    text-decoration: none;
    font-family: 'DM Sans', sans-serif;
    font-weight: 400;
    cursor: pointer;
    transition: all 0.2s;
  }
  .nav-cta:hover { background: var(--gold); color: var(--navy); }

  /* ── HERO ── */
  #home {
    min-height: 100vh;
    display: flex; align-items: center;
    padding: 8rem 4rem 5rem;
    position: relative;
    overflow: hidden;
  }
  .hero-grid-bg {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(201,168,76,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(201,168,76,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
  }
  .hero-glow {
    position: absolute;
    width: 600px; height: 600px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(201,168,76,0.07) 0%, transparent 70%);
    top: -100px; right: -100px;
    pointer-events: none;
  }
  .hero-inner {
    position: relative; z-index: 1;
    max-width: 1100px; margin: 0 auto; width: 100%;
  }
  .hero-eyebrow {
    display: inline-flex; align-items: center; gap: 0.75rem;
    font-size: 0.72rem; letter-spacing: 0.18em; text-transform: uppercase;
    color: var(--gold); font-weight: 400; margin-bottom: 2rem;
    opacity: 0; animation: fadeUp 0.8s 0.2s forwards;
  }
  .hero-eyebrow::before {
    content: ''; display: block;
    width: 32px; height: 0.5px; background: var(--gold);
  }
  .hero-h1 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(3rem, 7vw, 6rem);
    font-weight: 300;
    line-height: 1.08;
    color: var(--white);
    margin-bottom: 1.5rem;
    opacity: 0; animation: fadeUp 0.8s 0.4s forwards;
  }
  .hero-h1 em { font-style: italic; color: var(--gold-light); }
  .hero-sub {
    font-size: 1rem; color: var(--text-muted);
    max-width: 560px; line-height: 1.8;
    margin-bottom: 2.5rem;
    opacity: 0; animation: fadeUp 0.8s 0.6s forwards;
  }
  .hero-actions {
    display: flex; gap: 1rem; flex-wrap: wrap;
    opacity: 0; animation: fadeUp 0.8s 0.8s forwards;
  }
  .btn-primary {
    background: var(--gold);
    color: var(--navy);
    padding: 0.85rem 2.25rem;
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    text-decoration: none;
    font-family: 'DM Sans', sans-serif;
    font-weight: 500;
    transition: all 0.2s;
    display: inline-block;
  }
  .btn-primary:hover { background: var(--gold-light); }
  .btn-outline {
    border: 0.5px solid rgba(255,255,255,0.2);
    color: var(--text-body);
    padding: 0.85rem 2.25rem;
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    text-decoration: none;
    font-family: 'DM Sans', sans-serif;
    font-weight: 400;
    transition: all 0.2s;
    display: inline-block;
  }
  .btn-outline:hover { border-color: var(--gold); color: var(--gold); }
  .hero-stats {
    display: flex; gap: 3rem; margin-top: 4rem;
    padding-top: 2.5rem;
    border-top: 0.5px solid var(--border);
    opacity: 0; animation: fadeUp 0.8s 1s forwards;
  }
  .hero-stat-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.5rem; font-weight: 300;
    color: var(--gold-light); line-height: 1;
    margin-bottom: 0.25rem;
  }
  .hero-stat-label {
    font-size: 0.72rem; text-transform: uppercase;
    letter-spacing: 0.1em; color: var(--text-muted);
  }

  /* ── SECTIONS SHARED ── */
  section { padding: 7rem 4rem; }
  .section-inner { max-width: 1100px; margin: 0 auto; }
  .section-tag {
    display: inline-flex; align-items: center; gap: 0.75rem;
    font-size: 0.72rem; letter-spacing: 0.18em;
    text-transform: uppercase; color: var(--gold);
    margin-bottom: 1.25rem;
  }
  .section-tag::before {
    content: ''; width: 24px; height: 0.5px; background: var(--gold);
  }
  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2rem, 4vw, 3.25rem);
    font-weight: 300;
    color: var(--white); line-height: 1.15;
    margin-bottom: 1.25rem;
  }
  .section-title em { font-style: italic; color: var(--gold-light); }

  /* ── ABOUT ── */
  #about { background: var(--navy-mid); }
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1.6fr;
    gap: 5rem; align-items: start;
  }
  .about-left { position: sticky; top: 8rem; }
  .about-avatar {
    width: 100%; aspect-ratio: 3/4;
    background: var(--navy-soft);
    border: 0.5px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 1.5rem;
    position: relative; overflow: hidden;
  }
  .avatar-initials {
    font-family: 'Cormorant Garamond', serif;
    font-size: 5rem; font-weight: 300;
    color: var(--gold); letter-spacing: 0.05em;
  }
  .avatar-note {
    position: absolute; bottom: 1rem; left: 1rem; right: 1rem;
    font-size: 0.7rem; color: var(--text-muted);
    text-align: center; letter-spacing: 0.08em;
  }
  .creds-list { list-style: none; }
  .creds-list li {
    padding: 0.6rem 0;
    border-bottom: 0.5px solid var(--border);
    font-size: 0.8rem; color: var(--text-muted);
    display: flex; align-items: center; gap: 0.75rem;
  }
  .creds-list li::before {
    content: '—'; color: var(--gold); font-size: 0.7rem;
  }
  .about-body p {
    font-size: 1rem; line-height: 1.85;
    color: var(--text-body); margin-bottom: 1.5rem;
  }
  .about-body p.lead {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.35rem; font-weight: 300;
    font-style: italic; color: var(--white);
    line-height: 1.6;
  }
  .skills-grid {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 1rem; margin-top: 2.5rem;
  }
  .skill-item {
    padding: 1rem 1.25rem;
    border: 0.5px solid var(--border);
    background: rgba(201,168,76,0.03);
  }
  .skill-name {
    font-size: 0.8rem; font-weight: 500;
    color: var(--gold-light); margin-bottom: 0.25rem;
  }
  .skill-desc { font-size: 0.75rem; color: var(--text-muted); }

  /* ── SERVICES ── */
  #services { background: var(--navy); }
  .services-intro {
    max-width: 620px; margin-bottom: 4rem;
  }
  .services-intro p { color: var(--text-muted); font-size: 0.95rem; }
  .services-grid {
    display: grid; grid-template-columns: repeat(3, 1fr);
    gap: 1.5px; background: var(--border);
  }
  .service-card {
    background: var(--navy);
    padding: 2.5rem 2rem;
    position: relative; overflow: hidden;
    transition: background 0.3s;
  }
  .service-card:hover { background: var(--navy-soft); }
  .service-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0;
    height: 2px; background: var(--gold);
    transform: scaleX(0); transform-origin: left;
    transition: transform 0.3s;
  }
  .service-card:hover::before { transform: scaleX(1); }
  .service-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 3.5rem; font-weight: 300;
    color: rgba(201,168,76,0.1); line-height: 1;
    margin-bottom: 1.25rem;
  }
  .service-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem; font-weight: 400;
    color: var(--white); margin-bottom: 1rem;
    line-height: 1.25;
  }
  .service-desc {
    font-size: 0.85rem; color: var(--text-muted);
    line-height: 1.75; margin-bottom: 1.75rem;
  }
  .service-list { list-style: none; }
  .service-list li {
    font-size: 0.78rem; color: var(--text-body);
    padding: 0.4rem 0;
    border-bottom: 0.5px solid rgba(201,168,76,0.08);
    display: flex; gap: 0.6rem;
  }
  .service-list li::before { content: '›'; color: var(--gold); }
  .service-tag {
    margin-top: 1.75rem;
    display: inline-block;
    font-size: 0.7rem; letter-spacing: 0.1em;
    text-transform: uppercase; color: var(--gold);
    border: 0.5px solid var(--border);
    padding: 0.35rem 0.85rem;
  }

  /* ── WHY ME ── */
  #why { background: var(--navy-mid); }
  .why-grid {
    display: grid; grid-template-columns: 1.4fr 1fr;
    gap: 5rem; align-items: center;
  }
  .differentiator {
    display: flex; gap: 1.5rem;
    padding: 1.75rem 0;
    border-bottom: 0.5px solid var(--border);
  }
  .diff-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2rem; font-weight: 300;
    color: var(--gold); flex-shrink: 0;
    line-height: 1;
  }
  .diff-title {
    font-size: 0.9rem; font-weight: 500;
    color: var(--white); margin-bottom: 0.4rem;
  }
  .diff-text { font-size: 0.82rem; color: var(--text-muted); line-height: 1.7; }
  .cert-block {
    background: var(--navy-soft);
    border: 0.5px solid var(--border);
    padding: 2rem;
  }
  .cert-block-title {
    font-size: 0.7rem; text-transform: uppercase;
    letter-spacing: 0.12em; color: var(--gold);
    margin-bottom: 1.5rem;
  }
  .cert-item {
    padding: 0.85rem 0;
    border-bottom: 0.5px solid var(--border);
    font-size: 0.82rem; color: var(--text-body);
  }
  .cert-item:last-child { border-bottom: none; }
  .cert-item span { display: block; font-size: 0.7rem; color: var(--text-muted); margin-top: 2px; }

  /* ── CONTACT ── */
  #contact { background: var(--navy); }
  .contact-grid {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 5rem; align-items: start;
  }
  .contact-left p {
    font-size: 0.9rem; color: var(--text-muted);
    line-height: 1.8; margin-bottom: 2rem;
  }
  .contact-detail {
    display: flex; align-items: flex-start; gap: 1rem;
    margin-bottom: 1.25rem;
  }
  .contact-detail-label {
    font-size: 0.7rem; text-transform: uppercase;
    letter-spacing: 0.1em; color: var(--gold);
    min-width: 70px; padding-top: 2px;
  }
  .contact-detail-val {
    font-size: 0.85rem; color: var(--text-body);
  }
  .contact-form {
    display: flex; flex-direction: column; gap: 1rem;
  }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  .form-group { display: flex; flex-direction: column; gap: 0.4rem; }
  .form-label {
    font-size: 0.7rem; text-transform: uppercase;
    letter-spacing: 0.1em; color: var(--text-muted);
  }
  .form-input, .form-select, .form-textarea {
    background: var(--navy-soft);
    border: 0.5px solid var(--border);
    color: var(--text-body);
    padding: 0.75rem 1rem;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.85rem;
    font-weight: 300;
    outline: none;
    transition: border-color 0.2s;
    width: 100%;
  }
  .form-input:focus, .form-select:focus, .form-textarea:focus {
    border-color: var(--gold);
  }
  .form-textarea { resize: vertical; min-height: 120px; }
  .form-select { appearance: none; cursor: pointer; }
  .form-submit {
    background: var(--gold);
    color: var(--navy);
    border: none;
    padding: 1rem 2.5rem;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.8rem;
    font-weight: 500;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    cursor: pointer;
    transition: background 0.2s;
    align-self: flex-start;
  }
  .form-submit:hover { background: var(--gold-light); }
  .form-note { font-size: 0.75rem; color: var(--text-muted); margin-top: 0.25rem; }

  /* ── FOOTER ── */
  footer {
    padding: 2.5rem 4rem;
    border-top: 0.5px solid var(--border);
    display: flex; align-items: center; justify-content: space-between;
    flex-wrap: wrap; gap: 1rem;
  }
  .footer-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1rem; font-weight: 600;
    color: var(--gold); letter-spacing: 0.08em;
    text-transform: uppercase;
  }
  .footer-copy { font-size: 0.75rem; color: var(--text-muted); }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .reveal {
    opacity: 0; transform: translateY(28px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  /* ── MOBILE ── */
  @media (max-width: 900px) {
    nav { padding: 1.25rem 1.5rem; }
    .nav-links { display: none; }
    section { padding: 5rem 1.5rem; }
    #home { padding: 7rem 1.5rem 4rem; }
    .about-grid, .why-grid, .contact-grid { grid-template-columns: 1fr; gap: 2.5rem; }
    .about-left { position: static; }
    .services-grid { grid-template-columns: 1fr; }
    .skills-grid { grid-template-columns: 1fr; }
    .hero-stats { flex-wrap: wrap; gap: 1.5rem; }
    .form-row { grid-template-columns: 1fr; }
    footer { padding: 2rem 1.5rem; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a class="nav-logo" href="#home">P. Cuison</a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#why">Why Me</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a class="nav-cta" href="#contact">Book a Call</a>
</nav>

<!-- HERO -->
<section id="home">
  <div class="hero-grid-bg"></div>
  <div class="hero-glow"></div>
  <div class="hero-inner">
    <div class="hero-eyebrow">Executive Virtual Assistant</div>
    <h1 class="hero-h1">
      You need more than<br>
      a task-taker.<br>
      You need <em>a strategic<br>partner.</em>
    </h1>
    <p class="hero-sub">
      I'm Paulino — an Executive VA with 10+ years in project management, BPO operations, and stakeholder engagement. I help executives, business owners, and founders reclaim their time and grow their pipeline — without the overhead of a full-time hire.
    </p>
    <div class="hero-actions">
      <a class="btn-primary" href="#contact">Let's Work Together</a>
      <a class="btn-outline" href="#services">See My Services</a>
    </div>
    <div class="hero-stats">
      <div>
        <div class="hero-stat-num">10+</div>
        <div class="hero-stat-label">Years of Experience</div>
      </div>
      <div>
        <div class="hero-stat-num">3</div>
        <div class="hero-stat-label">Core Service Areas</div>
      </div>
      <div>
        <div class="hero-stat-num">LSS</div>
        <div class="hero-stat-label">Lean Six Sigma Certified</div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="section-inner">
    <div class="about-grid">
      <div class="about-left reveal">
        <div class="about-avatar">
          <div class="avatar-initials">PC</div>
          <div class="avatar-note">Replace with your professional photo</div>
        </div>
        <ul class="creds-list">
          <li>BA Communication — UP Baguio, 2012</li>
          <li>MA Filipino (Units) — UP Diliman</li>
          <li>Lean Six Sigma Yellow Belt</li>
          <li>ICMI L&D Certification</li>
          <li>iAspire Leadership Program</li>
          <li>Senior Project Coordinator — IDC</li>
          <li>Learning Services Lead — TELUS Int'l</li>
        </ul>
      </div>
      <div class="about-body reveal">
        <div class="section-tag">About Me</div>
        <h2 class="section-title">I didn't start as a<br><em>virtual assistant.</em><br>I started as a project leader.</h2>
        <p class="lead">"The best support isn't reactive — it's anticipatory. I deliver results before you realise you needed them."</p>
        <p>Over the past decade, I've managed complex programs, led cross-functional teams across BPO and market research environments, and advised C-suite executives on strategy, transitions, and operational readiness. I've prepared boardroom briefings and handled the operational details that made those decisions possible.</p>
        <p>Now I bring that same executive-level discipline to founders and leaders who need a right hand they can trust — someone who thinks ahead, communicates clearly, and delivers without micromanagement.</p>
        <p>My background in Learning & Development means I don't just execute your processes. I refine them. My project management experience means I don't just manage tasks. I manage outcomes.</p>
        <div class="skills-grid">
          <div class="skill-item">
            <div class="skill-name">Stakeholder Management</div>
            <div class="skill-desc">Executive briefings, client presentations, cross-functional alignment</div>
          </div>
          <div class="skill-item">
            <div class="skill-name">Risk Management</div>
            <div class="skill-desc">Proactive identification and mitigation across projects</div>
          </div>
          <div class="skill-item">
            <div class="skill-name">Process Improvement</div>
            <div class="skill-desc">Lean Six Sigma methodology applied to every workflow</div>
          </div>
          <div class="skill-item">
            <div class="skill-name">Strategic Communication</div>
            <div class="skill-desc">Clear, precise written and verbal communication across levels</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section id="services">
  <div class="section-inner">
    <div class="services-intro reveal">
      <div class="section-tag">Services</div>
      <h2 class="section-title">Three areas. <em>One trusted partner.</em></h2>
      <p>Every service I offer is built around one goal: giving you back your time while moving your business forward.</p>
    </div>
    <div class="services-grid">
      <div class="service-card reveal">
        <div class="service-num">01</div>
        <div class="service-name">Lead Generation &amp; Pipeline Building</div>
        <p class="service-desc">I identify, qualify, and organise prospect lists so your sales pipeline stays full — without you spending hours on research.</p>
        <ul class="service-list">
          <li>Targeted prospect research</li>
          <li>CRM data entry &amp; management</li>
          <li>Lead qualification &amp; scoring</li>
          <li>Outreach list preparation</li>
          <li>Pipeline reporting &amp; tracking</li>
        </ul>
        <div class="service-tag">Best for: Founders &amp; Sales Teams</div>
      </div>
      <div class="service-card reveal">
        <div class="service-num">02</div>
        <div class="service-name">Email Marketing Support</div>
        <p class="service-desc">From campaign planning to copywriting and scheduling, I manage your email marketing so your audience stays engaged and your offers convert.</p>
        <ul class="service-list">
          <li>Campaign strategy &amp; planning</li>
          <li>Email copywriting &amp; coordination</li>
          <li>List segmentation &amp; management</li>
          <li>Performance tracking &amp; reporting</li>
          <li>Automation setup support</li>
        </ul>
        <div class="service-tag">Best for: Coaches &amp; SMB Owners</div>
      </div>
      <div class="service-card reveal">
        <div class="service-num">03</div>
        <div class="service-name">Client Pre-Screening &amp; Interview Coordination</div>
        <p class="service-desc">I handle the intake process so you only meet candidates and clients who are already a strong fit — saving time and improving conversion quality.</p>
        <ul class="service-list">
          <li>Application &amp; inquiry screening</li>
          <li>Discovery call facilitation</li>
          <li>Evaluation using your criteria</li>
          <li>Scheduling &amp; coordination</li>
          <li>Summary reports for your review</li>
        </ul>
        <div class="service-tag">Best for: Agencies &amp; Executives</div>
      </div>
    </div>
  </div>
</section>

<!-- WHY ME -->
<section id="why">
  <div class="section-inner">
    <div class="why-grid">
      <div class="reveal">
        <div class="section-tag">Why Work With Me</div>
        <h2 class="section-title">The VA who thinks <em>like your most trusted executive.</em></h2>
        <div class="differentiator">
          <div class="diff-num">01</div>
          <div>
            <div class="diff-title">Project-Grade Execution</div>
            <div class="diff-text">Most VAs complete tasks. I deliver outcomes. My PM background means every engagement comes with accountability systems, risk awareness, and governance — not just a to-do list.</div>
          </div>
        </div>
        <div class="differentiator">
          <div class="diff-num">02</div>
          <div>
            <div class="diff-title">Executive-Level Communication</div>
            <div class="diff-text">I've prepared C-suite briefings, led stakeholder presentations, and managed multi-level communication across large organisations. Your clients and partners will be in good hands.</div>
          </div>
        </div>
        <div class="differentiator">
          <div class="diff-num">03</div>
          <div>
            <div class="diff-title">Process Improvement Built In</div>
            <div class="diff-text">As a Lean Six Sigma practitioner, I don't just follow your workflows — I identify inefficiencies and recommend improvements that compound over time.</div>
          </div>
        </div>
        <div class="differentiator">
          <div class="diff-num">04</div>
          <div>
            <div class="diff-title">No Micromanagement Needed</div>
            <div class="diff-text">A decade of managing cross-functional teams has made me deeply self-directed. You brief me once; I deliver consistently.</div>
          </div>
        </div>
      </div>
      <div class="reveal">
        <div class="cert-block">
          <div class="cert-block-title">Credentials &amp; Background</div>
          <div class="cert-item">
            Senior Project Coordinator
            <span>IDC Market Research Philippines — 2024 to Present</span>
          </div>
          <div class="cert-item">
            Learning &amp; Development Lead
            <span>Cloud Nine Solutions — 2024</span>
          </div>
          <div class="cert-item">
            Learning Services Lead
            <span>TELUS International Philippines — 2014 to 2023</span>
          </div>
          <div class="cert-item">
            Lean Six Sigma — Yellow Belt
            <span>TELUS International Philippines</span>
          </div>
          <div class="cert-item">
            ICMI Learning &amp; Development Certification
            <span>International certification in L&D</span>
          </div>
          <div class="cert-item">
            iAspire Accelerated Leadership Program
            <span>Leadership Development Training</span>
          </div>
          <div class="cert-item">
            BA Communication
            <span>University of the Philippines Baguio, 2012</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-inner">
    <div class="contact-grid">
      <div class="reveal">
        <div class="section-tag">Contact</div>
        <h2 class="section-title">Ready to delegate <em>with confidence?</em></h2>
        <p>Let's start with a 30-minute discovery call — no pressure, no commitment. We'll talk about your needs, your goals, and whether we're a good fit.</p>
        <div class="contact-detail">
          <div class="contact-detail-label">Email</div>
          <div class="contact-detail-val">paulinoii.cuison@gmail.com</div>
        </div>
        <div class="contact-detail">
          <div class="contact-detail-label">Phone</div>
          <div class="contact-detail-val">+63 969 047 2344</div>
        </div>
        <div class="contact-detail">
          <div class="contact-detail-label">Location</div>
          <div class="contact-detail-val">Dagupan City, Pangasinan, Philippines</div>
        </div>
        <div class="contact-detail">
          <div class="contact-detail-label">Availability</div>
          <div class="contact-detail-val">Open to project-based and retainer engagements</div>
        </div>
      </div>
      <div class="reveal">
        <form class="contact-form" onsubmit="handleSubmit(event)">
          <div class="form-row">
            <div class="form-group">
              <label class="form-label">First Name</label>
              <input class="form-input" type="text" placeholder="Jane" required>
            </div>
            <div class="form-group">
              <label class="form-label">Last Name</label>
              <input class="form-input" type="text" placeholder="Smith" required>
            </div>
          </div>
          <div class="form-group">
            <label class="form-label">Email Address</label>
            <input class="form-input" type="email" placeholder="jane@company.com" required>
          </div>
          <div class="form-group">
            <label class="form-label">I'm interested in</label>
            <select class="form-select form-input">
              <option value="">Select a service...</option>
              <option>Lead Generation &amp; Pipeline Building</option>
              <option>Email Marketing Support</option>
              <option>Client Pre-Screening &amp; Interview Coordination</option>
              <option>General Virtual Assistance</option>
              <option>Multiple Services</option>
            </select>
          </div>
          <div class="form-group">
            <label class="form-label">Tell me about your needs</label>
            <textarea class="form-textarea" placeholder="A brief overview of your project or requirements..."></textarea>
          </div>
          <button class="form-submit" type="submit">Send Message</button>
          <p class="form-note">I typically respond within 24 hours.</p>
        </form>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">Paulino II A. Cuison</div>
  <div class="footer-copy">© 2025 Paulino Cuison. Executive Virtual Assistant.</div>
</footer>

<script>
  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry, i) => {
      if (entry.isIntersecting) {
        setTimeout(() => entry.target.classList.add('visible'), i * 80);
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.1 });
  reveals.forEach(el => observer.observe(el));

  // Form submit
  function handleSubmit(e) {
    e.preventDefault();
    const btn = e.target.querySelector('.form-submit');
    btn.textContent = 'Message Sent!';
    btn.style.background = '#4a9c6f';
    btn.style.color = '#fff';
    setTimeout(() => {
      btn.textContent = 'Send Message';
      btn.style.background = '';
      btn.style.color = '';
      e.target.reset();
    }, 3000);
  }
</script>
</body>
</html>
