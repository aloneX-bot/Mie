
<html lang="en" data-type="service">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f7f7f2">
  <meta name="description" content="Make your Google Business Profile clearer, more complete and more trustworthy. MapMitra helps local businesses improve the way customers find them on Google Search and Maps.">
  <meta name="page-type" content="service">
  <meta name="site-kind" content="other">
  <title>MapMitra — Help Local Customers Find You</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      color-scheme: light;
      --paper: #f7f7f2;
      --paper-deep: #eeefe7;
      --white: #fff;
      --ink: #18231f;
      --muted: #626d66;
      --line: #dfe4db;
      --green: #176b4b;
      --green-dark: #104d37;
      --green-soft: #e2efe6;
      --lime: #c9e86b;
      --gold: #d7a84d;
      --red: #a84a3f;
      --shadow: 0 18px 55px rgba(23, 44, 33, .09);
      --radius: 22px;
      --font-body: "DM Sans", sans-serif;
      --font-display: "Manrope", sans-serif;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 90px; }
    body { margin: 0; background: var(--paper); color: var(--ink); font-family: var(--font-body); line-height: 1.6; -webkit-font-smoothing: antialiased; }
    body::selection { background: var(--lime); color: var(--ink); }
    a { color: inherit; text-decoration: none; }
    button, input, textarea { font: inherit; }
    button, a { touch-action: manipulation; }
    img { display: block; max-width: 100%; }
    .skip-link { position: absolute; left: 12px; top: -60px; z-index: 1000; background: var(--ink); color: white; padding: 12px 16px; border-radius: 10px; }
    .skip-link:focus { top: 12px; }
    :focus-visible { outline: 3px solid #bd8a2f; outline-offset: 4px; }
    .wrap { width: min(1160px, calc(100% - 44px)); margin-inline: auto; }
    .top-note { background: var(--ink); color: #e8eee8; text-align: center; font-size: 12px; padding: 8px 16px; letter-spacing: .02em; }
    header { position: sticky; top: 0; z-index: 50; background: rgba(247,247,242,.94); border-bottom: 1px solid rgba(223,228,219,.85); backdrop-filter: blur(14px); }
    .nav { height: 76px; display: flex; align-items: center; justify-content: space-between; gap: 24px; }
    .brand { display: inline-flex; align-items: center; gap: 10px; font: 800 21px var(--font-display); letter-spacing: -.06em; }
    .brand-mark { width: 34px; height: 34px; border-radius: 11px; display: grid; place-items: center; background: var(--green); color: white; font: 800 18px var(--font-display); letter-spacing: -.08em; }
    .nav-links { display: flex; align-items: center; gap: 28px; color: #45534a; font-size: 13px; font-weight: 600; }
    .nav-links a:hover { color: var(--green); }
    .btn { display: inline-flex; justify-content: center; align-items: center; gap: 9px; min-height: 48px; padding: 0 20px; border: 1px solid transparent; border-radius: 999px; background: var(--green); color: white; font-size: 13px; font-weight: 700; cursor: pointer; transition: transform .2s ease, background .2s ease, box-shadow .2s ease; }
    .btn:hover { transform: translateY(-2px); background: var(--green-dark); box-shadow: 0 9px 22px rgba(23,107,75,.18); }
    .btn:active { transform: translateY(0) scale(.98); }
    .btn-light { background: white; color: var(--ink); border-color: var(--line); }
    .btn-light:hover { background: var(--paper-deep); color: var(--ink); box-shadow: none; }
    .menu-toggle { display: none; width: 44px; height: 44px; border: 1px solid var(--line); border-radius: 50%; background: white; color: var(--ink); font-size: 20px; cursor: pointer; }
    .hero { padding: 76px 0 86px; overflow: hidden; }
    .hero-grid { display: grid; grid-template-columns: 1.02fr .98fr; align-items: center; gap: 58px; }
    .hero h1 { max-width: 650px; margin: 0; font: 800 clamp(42px, 5.7vw, 72px)/1.03 var(--font-display); letter-spacing: -.075em; text-wrap: balance; }
    .hero h1 span { color: var(--green); }
    .hero-copy { max-width: 540px; margin: 24px 0 28px; color: var(--muted); font-size: 17px; line-height: 1.75; }
    .hero-actions { display: flex; align-items: center; flex-wrap: wrap; gap: 12px; }
    .trust-line { margin-top: 22px; display: flex; align-items: center; gap: 10px; color: #667169; font-size: 12px; }
    .trust-dot { width: 8px; height: 8px; border-radius: 50%; background: #62a77a; box-shadow: 0 0 0 4px #e2efe6; }
    .hero-visual { position: relative; min-height: 490px; display: grid; place-items: center; }
    .photo-panel { position: absolute; inset: 12px 10px 25px 32px; overflow: hidden; border-radius: 30px; background: #d7e1d4; box-shadow: var(--shadow); }
    .photo-panel img { width: 100%; height: 100%; object-fit: cover; }
    .photo-panel::after { content: ""; position: absolute; inset: 0; background: linear-gradient(180deg, rgba(8,32,20,.02), rgba(8,32,20,.2)); }
    .profile-card { position: relative; z-index: 2; width: min(360px, 86%); margin: 65px 0 0 -35px; background: white; border: 1px solid rgba(255,255,255,.8); border-radius: 22px; padding: 18px; box-shadow: 0 22px 60px rgba(13,35,23,.22); transform: rotate(-2deg); }
    .profile-top { display: flex; gap: 12px; align-items: center; }
    .profile-thumb { width: 58px; height: 58px; border-radius: 15px; object-fit: cover; }
    .profile-name { font: 800 16px var(--font-display); letter-spacing: -.04em; }
    .profile-meta { color: #69756d; font-size: 11px; margin-top: 3px; }
    .stars { color: #d69a29; letter-spacing: 1px; font-size: 13px; }
    .profile-rating { color: #5c675f; font-size: 11px; margin-left: 4px; letter-spacing: 0; }
    .profile-desc { color: #5d6961; font-size: 12px; line-height: 1.55; margin: 15px 0; }
    .profile-actions { display: grid; grid-template-columns: repeat(3,1fr); gap: 7px; }
    .profile-actions span { text-align: center; padding: 9px 4px; border-radius: 9px; background: #f1f6f1; color: var(--green); font-size: 10px; font-weight: 700; }
    .float-note { position: absolute; z-index: 3; right: -4px; bottom: 36px; background: var(--lime); color: #24311b; border-radius: 16px; padding: 13px 17px; font-size: 12px; font-weight: 800; transform: rotate(3deg); box-shadow: 0 10px 25px rgba(27,48,20,.12); }
    .section { padding: 92px 0; }
    .section-white { background: white; }
    .section-dark { background: #17251e; color: white; }
    .section-head { max-width: 680px; margin-bottom: 42px; }
    .section-head h2 { margin: 0; font: 800 clamp(32px,4.3vw,52px)/1.08 var(--font-display); letter-spacing: -.065em; text-wrap: balance; }
    .section-head p { margin: 16px 0 0; max-width: 610px; color: var(--muted); font-size: 15px; line-height: 1.75; }
    .section-dark .section-head p { color: #b9c5bc; }
    .split { display: grid; grid-template-columns: 1fr 1fr; gap: 54px; align-items: center; }
    .photo-story { overflow: hidden; border-radius: 26px; min-height: 390px; background: #e5eadf; }
    .photo-story img { width: 100%; height: 100%; min-height: 390px; object-fit: cover; transition: transform .5s ease; }
    .photo-story:hover img { transform: scale(1.025); }
    .plain-list { display: grid; gap: 22px; }
    .plain-item { display: grid; grid-template-columns: 42px 1fr; gap: 14px; align-items: start; }
    .check-icon { width: 38px; height: 38px; display: grid; place-items: center; border-radius: 13px; background: var(--green-soft); color: var(--green); font-weight: 800; }
    .plain-item h3 { margin: 0 0 5px; font: 700 17px var(--font-display); letter-spacing: -.03em; }
    .plain-item p { margin: 0; color: var(--muted); font-size: 13px; line-height: 1.7; }
    .demo-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }
    .demo-card { padding: 26px; border-radius: 22px; background: #f7f8f4; border: 1px solid var(--line); }
    .demo-card.good { background: #eff6ef; border-color: #d4e5d5; }
    .demo-label { display: inline-flex; padding: 6px 10px; border-radius: 99px; background: #e9ece7; color: #5e675f; font-size: 10px; font-weight: 800; text-transform: uppercase; letter-spacing: .09em; }
    .good .demo-label { background: #d9eddd; color: #23633e; }
    .demo-card h3 { margin: 15px 0 8px; font: 800 22px var(--font-display); letter-spacing: -.05em; }
    .demo-card p { color: var(--muted); font-size: 13px; margin: 0 0 18px; }
    .demo-lines { display: grid; gap: 9px; }
    .demo-line { display: flex; align-items: center; gap: 9px; font-size: 12px; color: #4e5b52; }
    .demo-line b { margin-left: auto; color: #8b958d; font-size: 11px; font-weight: 600; }
    .demo-line .yes { color: var(--green); font-weight: 900; }
    .demo-line .no { color: var(--red); font-weight: 900; }
    .note { color: #7a847b; font-size: 11px; margin-top: 17px; }
    .steps { display: grid; grid-template-columns: repeat(3,1fr); gap: 28px; }
    .step { padding-top: 20px; border-top: 1px solid #53645a; }
    .step-number { color: var(--lime); font: 800 13px var(--font-display); }
    .step h3 { margin: 16px 0 9px; font: 700 21px var(--font-display); letter-spacing: -.04em; }
    .step p { margin: 0; max-width: 310px; color: #b9c5bc; font-size: 13px; line-height: 1.75; }
    .audit-wrap { display: grid; grid-template-columns: .9fr 1.1fr; gap: 50px; align-items: start; }
    .audit-intro h2 { margin: 0; font: 800 clamp(32px,4vw,48px)/1.08 var(--font-display); letter-spacing: -.065em; }
    .audit-intro p { color: var(--muted); font-size: 14px; line-height: 1.8; max-width: 440px; }
    .audit-box { padding: 28px; border-radius: 24px; background: white; border: 1px solid var(--line); box-shadow: var(--shadow); }
    .audit-box h3 { margin: 0 0 6px; font: 800 20px var(--font-display); letter-spacing: -.04em; }
    .audit-box > p { margin: 0 0 20px; color: var(--muted); font-size: 12px; }
    .audit-list { display: grid; gap: 0; }
    .audit-row { display: flex; gap: 12px; align-items: center; padding: 13px 0; border-top: 1px solid #edf0eb; cursor: pointer; font-size: 13px; }
    .audit-row input { width: 19px; height: 19px; accent-color: var(--green); flex: 0 0 auto; }
    .audit-result { margin-top: 20px; padding: 16px; border-radius: 15px; background: #f0f5ee; display: flex; align-items: center; justify-content: space-between; gap: 16px; }
    .audit-result strong { display: block; font: 800 25px var(--font-display); letter-spacing: -.05em; color: var(--green); }
    .audit-result span { color: #647167; font-size: 11px; }
    .audit-result button { border: 0; background: transparent; color: var(--green); font-weight: 800; font-size: 12px; cursor: pointer; text-decoration: underline; text-underline-offset: 4px; }
    .service-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 34px 55px; }
    .service { border-top: 1px solid var(--line); padding-top: 20px; }
    .service h3 { margin: 0 0 8px; font: 800 19px var(--font-display); letter-spacing: -.04em; }
    .service p { margin: 0; color: var(--muted); font-size: 13px; line-height: 1.75; }
    .about-band { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center; }
    .about-band h2 { margin: 0; font: 800 clamp(32px,4vw,48px)/1.08 var(--font-display); letter-spacing: -.065em; }
    .about-band p { color: #c0ccc3; font-size: 14px; line-height: 1.8; }
    .about-points { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 25px; }
    .about-points span { border: 1px solid #42564a; border-radius: 12px; padding: 12px; color: #e1e9e2; font-size: 12px; }
    .faq { max-width: 820px; }
    .faq details { border-top: 1px solid var(--line); padding: 18px 0; }
    .faq details:last-child { border-bottom: 1px solid var(--line); }
    .faq summary { list-style: none; cursor: pointer; font: 700 16px var(--font-display); letter-spacing: -.025em; display: flex; justify-content: space-between; gap: 20px; }
    .faq summary::-webkit-details-marker { display: none; }
    .faq summary::after { content: "+"; color: var(--green); font-size: 22px; line-height: 1; }
    .faq details[open] summary::after { content: "−"; }
    .faq details p { color: var(--muted); font-size: 13px; line-height: 1.8; max-width: 700px; margin: 12px 0 0; }
    .cta-panel { background: var(--lime); color: #1b2b1e; border-radius: 28px; padding: 48px; display: flex; align-items: center; justify-content: space-between; gap: 28px; }
    .cta-panel h2 { max-width: 600px; margin: 0; font: 800 clamp(30px,4vw,46px)/1.08 var(--font-display); letter-spacing: -.065em; }
    .cta-panel p { margin: 12px 0 0; max-width: 520px; color: #43513b; font-size: 13px; }
    .cta-panel .btn { flex: 0 0 auto; background: var(--ink); color: white; }
    .cta-panel .btn:hover { background: #304137; }
    footer { padding: 32px 0; background: #101b15; color: #dce5dc; }
    .footer-row { display: flex; justify-content: space-between; align-items: center; gap: 25px; }
    .footer-copy { color: #9eada2; font-size: 11px; max-width: 570px; }
    .footer-links { display: flex; gap: 18px; color: #dce5dc; font-size: 11px; }
    .toast { position: fixed; z-index: 100; left: 50%; bottom: 24px; transform: translate(-50%, 20px); opacity: 0; pointer-events: none; background: var(--ink); color: white; border-radius: 12px; padding: 12px 18px; box-shadow: var(--shadow); font-size: 13px; transition: opacity .2s ease, transform .2s ease; max-width: calc(100% - 30px); text-align: center; }
    .toast.show { opacity: 1; transform: translate(-50%,0); }
    [data-enter] { animation: rise .8s cubic-bezier(.2,.8,.2,1) both; }
    @keyframes rise { from { opacity: 0; transform: translateY(18px); } to { opacity: 1; transform: translateY(0); } }
    @media (max-width: 850px) {
      .nav-links { gap: 15px; }
      .hero-grid { gap: 28px; }
      .hero-visual { min-height: 420px; }
      .split, .audit-wrap, .about-band { gap: 34px; }
    }
    @media (max-width: 700px) {
      .wrap { width: min(100% - 32px, 560px); }
      .top-note { font-size: 10px; }
      .nav { height: 66px; }
      .menu-toggle { display: inline-grid; place-items: center; }
      .nav-cta { display: none; }
      .nav-links { display: none; position: absolute; top: 66px; left: 0; right: 0; padding: 18px 22px 22px; background: var(--paper); border-bottom: 1px solid var(--line); flex-direction: column; align-items: stretch; gap: 0; }
      .nav-links.open { display: flex; }
      .nav-links a { padding: 12px 0; border-bottom: 1px solid var(--line); }
      .hero { padding: 52px 0 60px; }
      .hero-grid, .split, .audit-wrap, .about-band { grid-template-columns: 1fr; }
      .hero h1 { font-size: clamp(42px, 12vw, 60px); }
      .hero-copy { font-size: 15px; }
      .hero-visual { min-height: 390px; margin-top: 4px; }
      .photo-panel { inset: 8px 8px 15px 18px; }
      .profile-card { margin: 48px 0 0 -20px; }
      .float-note { right: 0; bottom: 22px; }
      .section { padding: 68px 0; }
      .section-head { margin-bottom: 30px; }
      .demo-grid, .steps, .service-grid { grid-template-columns: 1fr; }
      .demo-card { padding: 22px; }
      .photo-story, .photo-story img { min-height: 280px; }
      .audit-box { padding: 21px; }
      .cta-panel { padding: 30px 24px; align-items: flex-start; flex-direction: column; }
      .footer-row { align-items: flex-start; flex-direction: column; }
    }
    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
    }
  </style>
</head>
<body>
  <a class="skip-link" href="#main">Skip to content</a>
  <div class="top-note">Simple Google Business Profile help for local businesses</div>
  <header>
    <div class="wrap nav">
      <a class="brand" href="#home" aria-label="MapMitra home"><span class="brand-mark">M</span>mapmitra</a>
      <nav class="nav-links" id="navLinks" aria-label="Main navigation">
        <a href="#how">How it works</a>
        <a href="#services">What we improve</a>
        <a href="#about">About us</a>
        <a href="#faq">FAQs</a>
      </nav>
      <a class="btn nav-cta" href="#contact">Check my profile <span aria-hidden="true">↗</span></a>
      <button class="menu-toggle" id="menuToggle" aria-label="Open navigation menu" aria-expanded="false" aria-controls="navLinks">☰</button>
    </div>
  </header>

  <main id="main">
    <section class="hero" id="home">
      <div class="wrap hero-grid">
        <div data-enter>
          <h1>When people search nearby, <span>help them choose you.</span></h1>
          <p class="hero-copy">Your Google listing is often the first thing a customer sees. We make it clear, complete and trustworthy — so people can understand your business before they call, visit or message you.</p>
          <div class="hero-actions">
            <a class="btn" href="#contact">Get a free profile check <span aria-hidden="true">↗</span></a>
            <a class="btn btn-light" href="#how">See how it works</a>
          </div>
          <div class="trust-line"><span class="trust-dot"></span> Simple support for shops, clinics, cafés and local services</div>
        </div>
        <div class="hero-visual" aria-label="Example of a clear and complete local business listing">
          <div class="photo-panel">
            <img src="https://images.unsplash.com/photo-1554118811-1e0d58224f24?auto=format&fit=crop&w=1200&q=85" width="1200" height="1400" alt="Warm, welcoming local café interior">
          </div>
          <div class="profile-card">
            <div class="profile-top">
              <img class="profile-thumb" src="https://images.unsplash.com/photo-1559925393-8be0ec4767c8?auto=format&fit=crop&w=160&q=80" width="160" height="160" alt="Coffee and café counter">
              <div>
                <div class="profile-name">The Corner Café</div>
                <div class="profile-meta">Coffee shop · Pune</div>
                <div><span class="stars" aria-label="Five star example">★★★★★</span><span class="profile-rating">Example profile</span></div>
              </div>
            </div>
            <p class="profile-desc">Fresh coffee, quick bites and a comfortable place to catch up. Find our menu, opening hours and directions before you visit.</p>
            <div class="profile-actions"><span>Directions</span><span>Call</span><span>Website</span></div>
          </div>
          <div class="float-note">Clear details. More confidence.</div>
        </div>
      </div>
    </section>

    <section class="section section-white">
      <div class="wrap split">
        <div class="photo-story">
          <img src="https://images.unsplash.com/photo-1521737711867-e3b97375f902?auto=format&fit=crop&w=1100&q=85" width="1100" height="900" loading="lazy" alt="Small business owners discussing their work together">
        </div>
        <div>
          <div class="section-head">
            <h2>Your business may be great. Does your Google listing show it?</h2>
            <p>People often check a business online before deciding where to spend their time and money. If your details are missing or confusing, they may move on to another option.</p>
          </div>
          <div class="plain-list">
            <div class="plain-item"><span class="check-icon">✓</span><div><h3>People can understand what you do</h3><p>A clear business description explains your services in everyday words.</p></div></div>
            <div class="plain-item"><span class="check-icon">✓</span><div><h3>People can find the right details</h3><p>Correct hours, phone number, address, services and photos make choosing easier.</p></div></div>
            <div class="plain-item"><span class="check-icon">✓</span><div><h3>People can feel more confident</h3><p>Real photos and thoughtful replies to genuine reviews help customers know what to expect.</p></div></div>
          </div>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="wrap">
        <div class="section-head">
          <h2>Here’s the difference a well-managed profile can make.</h2>
          <p>This is an example, not a real client result. It shows how missing information can be replaced with useful, customer-friendly details.</p>
        </div>
        <div class="demo-grid">
          <article class="demo-card">
            <span class="demo-label">An incomplete listing</span>
            <h3>Business name only</h3>
            <p>A customer finds the name, but still has questions before visiting.</p>
            <div class="demo-lines">
              <div class="demo-line"><span class="no">×</span> No useful business description</div>
              <div class="demo-line"><span class="no">×</span> Services are not listed clearly</div>
              <div class="demo-line"><span class="no">×</span> Few or outdated photos</div>
              <div class="demo-line"><span class="no">×</span> Opening hours may be missing</div>
              <div class="demo-line"><span class="no">×</span> Reviews have no owner replies</div>
            </div>
          </article>
          <article class="demo-card good">
            <span class="demo-label">A more helpful listing</span>
            <h3>Clear and complete</h3>
            <p>Customers can quickly see what you offer and how to reach you.</p>
            <div class="demo-lines">
              <div class="demo-line"><span class="yes">✓</span> Simple, accurate description</div>
              <div class="demo-line"><span class="yes">✓</span> Services and categories checked</div>
              <div class="demo-line"><span class="yes">✓</span> Real, recent business photos</div>
              <div class="demo-line"><span class="yes">✓</span> Correct hours and contact details</div>
              <div class="demo-line"><span class="yes">✓</span> Genuine reviews answered politely</div>
            </div>
          </article>
        </div>
        <p class="note">A better profile can support discovery and customer confidence. It cannot guarantee a higher Google ranking, more calls or more sales.</p>
      </div>
    </section>

    <section class="section section-dark" id="how">
      <div class="wrap">
        <div class="section-head">
          <h2>Getting started should be easy.</h2>
          <p>You do not need to learn complicated marketing tools. We explain what needs attention and help you improve it step by step.</p>
        </div>
        <div class="steps">
          <article class="step"><span class="step-number">STEP 1</span><h3>We check your listing</h3><p>We review the information customers can see, such as your business details, services, photos and reviews.</p></article>
          <article class="step"><span class="step-number">STEP 2</span><h3>We show you what is missing</h3><p>You get a simple explanation of what is already good and what could be clearer or more complete.</p></article>
          <article class="step"><span class="step-number">STEP 3</span><h3>We help improve it</h3><p>With your approval and access, we help update the profile and show you what has changed.</p></article>
        </div>
      </div>
    </section>

    <section class="section section-white" id="check">
      <div class="wrap audit-wrap">
        <div class="audit-intro">
          <h2>Is your Google profile ready for customers?</h2>
          <p>Try this quick self-check. Tick the things your profile already has. You will get a simple result and know what to look at next.</p>
          <p class="note">This checklist is a guide, not an official Google score or ranking test.</p>
        </div>
        <div class="audit-box">
          <h3>Your quick profile check</h3>
          <p>Tick each item if it is accurate and up to date.</p>
          <div class="audit-list" id="auditList">
            <label class="audit-row"><input type="checkbox" value="1"> Correct business name and category</label>
            <label class="audit-row"><input type="checkbox" value="1"> Clear description of what you offer</label>
            <label class="audit-row"><input type="checkbox" value="1"> Correct phone number and address or service area</label>
            <label class="audit-row"><input type="checkbox" value="1"> Accurate opening hours</label>
            <label class="audit-row"><input type="checkbox" value="1"> Services or products are easy to understand</label>
            <label class="audit-row"><input type="checkbox" value="1"> Recent, genuine photos of your business</label>
            <label class="audit-row"><input type="checkbox" value="1"> You reply to genuine customer reviews</label>
          </div>
          <div class="audit-result" aria-live="polite">
            <div><strong id="auditScore">0 / 7</strong><span id="auditMessage">Start by checking the items above.</span></div>
            <button type="button" id="resetAudit">Reset check</button>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="services">
      <div class="wrap">
        <div class="section-head">
          <h2>What we can help improve.</h2>
          <p>We focus on the parts of your Google Business Profile that help customers understand and contact your business.</p>
        </div>
        <div class="service-grid">
          <article class="service"><h3>Business information</h3><p>Check your name, category, address or service area, phone number, website and opening hours for accuracy.</p></article>
          <article class="service"><h3>Description and services</h3><p>Write a natural description and organise your services so customers know what you actually provide.</p></article>
          <article class="service"><h3>Photos and updates</h3><p>Help choose and organise genuine photos, and prepare useful updates about your business when appropriate.</p></article>
          <article class="service"><h3>Review support</h3><p>Set up a simple way to ask real customers for honest feedback and reply professionally to reviews.</p></article>
          <article class="service"><h3>Profile clean-up</h3><p>Find missing, outdated or confusing details and make a clear improvement plan with you.</p></article>
          <article class="service"><h3>Monthly care (optional)</h3><p>Keep important details up to date and help you stay on top of new reviews and profile updates.</p></article>
        </div>
      </div>
    </section>

    <section class="section section-dark" id="about">
      <div class="wrap about-band">
        <div>
          <h2>Local business deserves to be seen clearly.</h2>
          <div class="about-points"><span>Plain, simple explanations</span><span>Work approved by you</span><span>Honest profile improvements</span><span>No ranking promises</span></div>
        </div>
        <div>
          <p>MapMitra is a local business profile support service. We help business owners who are busy running their shop, clinic, café or service — and may not have the time or know-how to manage their Google listing.</p>
          <p>Our approach is simple: understand your business, explain what customers see, and help make your profile more useful. We do not sell fake reviews, use misleading information or promise guaranteed rankings.</p>
          <p>We are an independent service and are not affiliated with or endorsed by Google.</p>
        </div>
      </div>
    </section>

    <section class="section section-white" id="faq">
      <div class="wrap">
        <div class="section-head">
          <h2>Questions business owners often ask.</h2>
          <p>No technical language. Just the answers you need to decide if this service is right for your business.</p>
        </div>
        <div class="faq">
          <details><summary>What is a Google Business Profile?</summary><p>It is the business information panel that can appear when people search for your business on Google Search or Google Maps. It can show details like your address, phone number, hours, photos, services and customer reviews.</p></details>
          <details><summary>Do I need a website to have a profile?</summary><p>No. A business can have a Google Business Profile without having its own website, as long as it meets Google's eligibility rules.</p></details>
          <details><summary>Will this guarantee more customers or a top ranking?</summary><p>No. No one can honestly guarantee a specific Google ranking, number of calls or sales. A complete and accurate profile can make it easier for people to understand your business, but results depend on many factors.</p></details>
          <details><summary>Do you create or buy reviews?</summary><p>No. Reviews should come from real customer experiences. We can help you make it easier to request honest feedback and respond to reviews, but we never create fake reviews, offer rewards for reviews or filter out unhappy customers.</p></details>
          <details><summary>Will you make changes without asking me?</summary><p>No. We explain the suggested changes first. You stay in control of your business information and approve the work before anything is changed.</p></details>
          <details><summary>What if I already have a Google profile?</summary><p>That is completely fine. We can review the profile you already have and identify useful improvements. You should remain the owner of your profile and grant only the access needed for the work.</p></details>
        </div>
      </div>
    </section>

    <section class="section" id="contact">
      <div class="wrap">
        <div class="cta-panel">
          <div>
            <h2>Let’s make your business easier to understand online.</h2>
            <p>Send us your business name and area. We’ll start with a simple profile check and explain what could be improved.</p>
          </div>
          <a class="btn" href="#contact-form">Request a free check <span aria-hidden="true">↗</span></a>
        </div>
        <div class="split" style="margin-top:42px;align-items:start">
          <div>
            <h2 style="font:800 30px/1.1 var(--font-display);letter-spacing:-.06em;margin:0 0 12px">Tell us about your business.</h2>
            <p style="color:var(--muted);font-size:13px;max-width:430px">Fill in these basic details. The button will prepare a WhatsApp message for you. You can review it before sending.</p>
          </div>
          <form class="audit-box" id="contact-form">
            <label for="businessName" style="display:block;font-size:12px;font-weight:700;margin-bottom:6px">Business name</label>
            <input id="businessName" name="businessName" autocomplete="organization" required placeholder="Example: Sharma Dental Clinic…" style="width:100%;padding:13px 14px;border:1px solid var(--line);border-radius:11px;margin-bottom:14px;font-size:16px">
            <label for="businessArea" style="display:block;font-size:12px;font-weight:700;margin-bottom:6px">Your area or city</label>
            <input id="businessArea" name="businessArea" autocomplete="address-level2" required placeholder="Example: Baramati, Maharashtra…" style="width:100%;padding:13px 14px;border:1px solid var(--line);border-radius:11px;margin-bottom:14px;font-size:16px">
            <label for="businessType" style="display:block;font-size:12px;font-weight:700;margin-bottom:6px">What type of business is it?</label>
            <input id="businessType" name="businessType" autocomplete="off" placeholder="Example: Salon, clinic, restaurant…" style="width:100%;padding:13px 14px;border:1px solid var(--line);border-radius:11px;margin-bottom:18px;font-size:16px">
            <button class="btn" type="submit" style="width:100%">Prepare WhatsApp message ↗</button>
            <p id="formStatus" role="status" style="font-size:11px;color:var(--muted);margin:12px 0 0">Your details stay in this browser until you choose to send the message.</p>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap footer-row">
      <div>
        <a class="brand" href="#home" style="color:white"><span class="brand-mark">M</span>mapmitra</a>
        <p class="footer-copy">Independent Google Business Profile support for local businesses. Not affiliated with Google. Google and Google Maps are trademarks of Google LLC.</p>
      </div>
      <div class="footer-links"><a href="#services">Services</a><a href="#about">About</a><a href="#faq">FAQs</a><a href="#contact">Contact</a></div>
    </div>
    <div class="wrap" style="border-top:1px solid #34443a;margin-top:24px;padding-top:17px;color:#819187;font-size:10px">© <span id="year"></span> MapMitra. All rights reserved.</div>
  </footer>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <script>
    // SETUP: Replace this with your WhatsApp number in international format, digits only.
    // Example for India: 919876543210
    const WHATSAPP_NUMBER = "91XXXXXXXXXX";

    const menuToggle = document.getElementById("menuToggle");
    const navLinks = document.getElementById("navLinks");
    menuToggle.addEventListener("click", () => {
      const isOpen = navLinks.classList.toggle("open");
      menuToggle.setAttribute("aria-expanded", String(isOpen));
      menuToggle.setAttribute("aria-label", isOpen ? "Close navigation menu" : "Open navigation menu");
      menuToggle.textContent = isOpen ? "×" : "☰";
    });
    navLinks.querySelectorAll("a").forEach(link => link.addEventListener("click", () => {
      navLinks.classList.remove("open");
      menuToggle.setAttribute("aria-expanded", "false");
      menuToggle.setAttribute("aria-label", "Open navigation menu");
      menuToggle.textContent = "☰";
    }));

    const auditInputs = [...document.querySelectorAll("#auditList input")];
    const auditScore = document.getElementById("auditScore");
    const auditMessage = document.getElementById("auditMessage");
    function updateAudit() {
      const checked = auditInputs.filter(input => input.checked).length;
      auditScore.textContent = `${checked} / ${auditInputs.length}`;
      if (checked === 7) auditMessage.textContent = "Great start — keep your details accurate and current.";
      else if (checked >= 5) auditMessage.textContent = "Good progress. Review the items you left unticked.";
      else if (checked >= 3) auditMessage.textContent = "Some important details may need attention.";
      else auditMessage.textContent = "Start with the basics: hours, contact details and description.";
    }
    auditInputs.forEach(input => input.addEventListener("change", updateAudit));
    document.getElementById("resetAudit").addEventListener("click", () => {
      auditInputs.forEach(input => input.checked = false);
      updateAudit();
    });

    const toast = document.getElementById("toast");
    let toastTimer;
    function showToast(message) {
      toast.textContent = message;
      toast.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toast.classList.remove("show"), 3200);
    }

    document.getElementById("contact-form").addEventListener("submit", event => {
      event.preventDefault();
      const name = document.getElementById("businessName").value.trim();
      const area = document.getElementById("businessArea").value.trim();
      const type = document.getElementById("businessType").value.trim() || "Not specified";
      if (!name || !area) {
        showToast("Please add your business name and area.");
        return;
      }
      const message = `Hello MapMitra! I would like a free Google Business Profile check.\\n\\nBusiness: ${name}\\nArea: ${area}\\nBusiness type: ${type}`;
      if (!/^\\d{10,15}$/.test(WHATSAPP_NUMBER)) {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(message).then(() => {
            showToast("Message copied. Add your WhatsApp number in the website code to activate the chat button.");
          }).catch(() => showToast("Add your WhatsApp number in the website code to activate this form."));
        } else {
          showToast("Add your WhatsApp number in the website code to activate this form.");
        }
        return;
      }
      const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
      window.open(url, "_blank", "noopener,noreferrer");
      showToast("WhatsApp message prepared. Review it before sending.");
    });

    document.getElementById("year").textContent = new Date().getFullYear();
  </script>
</body>
</html>
