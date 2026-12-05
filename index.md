
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mohsen Sadr</title>

    <script type="text/x-mathjax-config">
        MathJax.Hub.Config({
            tex2jax: {
                inlineMath: [['$', '$'], ['\\(', '\\)']],
                displayMath: [['$$', '$$'], ['\\[', '\\]']],
                processEscapes: true
            }
        });
    </script>
    <script type="text/javascript" async
            src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.7/MathJax.js?config=TeX-MML-AM_CHTML">
    </script>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=IBM+Plex+Sans:wght@400;500;600&family=STIX+Two+Text:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">

<style>
:root{
  --bg:#F3F4F8; --surface:#FFFFFF; --surface-2:#EAEDF5;
  --ink:#191C2A; --ink-soft:#545977; --ink-faint:#8B8FAA;
  --line:#DBDEEA; --line-strong:#C7CBDE;
  --accent:#1B72AD; --accent-ink:#0E4F79; --accent-soft:#E1F0FA;
  --accent-2:#333B6E;
  --serif:'STIX Two Text', 'Iowan Old Style', 'Palatino Linotype', Georgia, serif;
  --sans:'IBM Plex Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --mono:'IBM Plex Mono', ui-monospace, SFMono-Regular, Menlo, monospace;
  --nav-h:4.25rem;
  --measure:42rem;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#0C0E16; --surface:#12141F; --surface-2:#191C2C;
    --ink:#ECEDF5; --ink-soft:#A7ACC6; --ink-faint:#6D7290;
    --line:#262A3E; --line-strong:#343A54;
    --accent:#7ECBFF; --accent-ink:#A8DDFF; --accent-soft:rgba(126,203,255,0.16);
    --accent-2:#8E97DE;
  }
}
:root[data-theme="dark"]{
  --bg:#0C0E16; --surface:#12141F; --surface-2:#191C2C;
  --ink:#ECEDF5; --ink-soft:#A7ACC6; --ink-faint:#6D7290;
  --line:#262A3E; --line-strong:#343A54;
  --accent:#7ECBFF; --accent-ink:#A8DDFF; --accent-soft:rgba(126,203,255,0.16);
  --accent-2:#8E97DE;
}

*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  background:var(--bg); color:var(--ink); font-family:var(--sans);
  font-size:16px; line-height:1.65; -webkit-font-smoothing:antialiased;
}
::selection{background:var(--accent-soft); color:var(--accent-ink)}
a{color:inherit}
img{display:block; max-width:100%}
h1,h2,h3{font-family:var(--serif); text-wrap:balance; font-weight:600}
.container{max-width:72rem; margin:0 auto; padding:0 clamp(1.25rem,4vw,3rem)}
.measure{max-width:var(--measure)}
section{scroll-margin-top:calc(var(--nav-h) + 1rem)}

/* ---------- utility ---------- */
.kicker{
  font-family:var(--mono); font-size:.72rem; letter-spacing:.14em; text-transform:uppercase;
  color:var(--accent); font-weight:500;
}
.eyebrow{
  font-family:var(--mono); font-size:.7rem; letter-spacing:.12em; text-transform:uppercase;
  color:var(--ink-faint); font-weight:500;
}
.tnum{ font-variant-numeric:tabular-nums; }
.section-head{ display:flex; align-items:baseline; gap:1rem; justify-content:space-between; margin-bottom:2rem; }
.section-head h2{ font-size:clamp(1.5rem,2.4vw,1.9rem); }
.section-head .idx{ font-family:var(--mono); font-size:.8rem; color:var(--ink-faint); white-space:nowrap; }
.chip-row{ display:flex; flex-wrap:wrap; gap:.5rem; margin-top:1rem; }
.chip{
  font-family:var(--mono); font-size:.75rem; padding:.35rem .7rem; border-radius:999px;
  border:1px solid var(--line-strong); color:var(--ink-soft); text-decoration:none;
  transition:border-color .18s, color .18s, background .18s;
}
.chip:hover{ border-color:var(--accent); color:var(--accent-ink); background:var(--accent-soft); }
.link{ color:var(--accent-ink); text-decoration:underline; text-decoration-color:var(--accent-soft); text-underline-offset:.18em; transition:text-decoration-color .18s;}
.link:hover{ text-decoration-color:var(--accent); }

/* ---------- nav ---------- */
.nav{
  position:sticky; top:0; z-index:50; height:var(--nav-h);
  display:flex; align-items:center; backdrop-filter:blur(10px);
  background:color-mix(in srgb, var(--bg) 82%, transparent);
  border-bottom:1px solid var(--line);
}
.nav .container{ display:flex; align-items:center; justify-content:space-between; gap:2rem; }
.nav-mark{ font-family:var(--serif); font-weight:600; font-size:1.05rem; text-decoration:none; color:var(--ink); }
.nav-mark em{ color:var(--accent); font-style:normal; }
.nav-links{ display:flex; gap:1.6rem; list-style:none; }
.nav-links a{
  font-family:var(--mono); font-size:.76rem; letter-spacing:.04em; text-transform:uppercase;
  text-decoration:none; color:var(--ink-soft); padding:.3rem 0; border-bottom:1px solid transparent;
  transition:color .18s, border-color .18s;
}
.nav-links a:hover{ color:var(--ink); border-color:var(--accent); }
.nav-ext{ display:flex; gap:1rem; font-family:var(--mono); font-size:.72rem; }
.nav-ext a{ text-decoration:none; color:var(--ink-faint); transition:color .18s; }
.nav-ext a:hover{ color:var(--accent-ink); }
@media (max-width:860px){
  .nav-links, .nav-ext{ display:none; }
}

/* ---------- hero ---------- */
.hero{ position:relative; padding:clamp(3rem,8vw,6rem) 0 clamp(2.5rem,6vw,4rem); overflow:hidden; }
.hero-grid{ display:grid; grid-template-columns:1.15fr .85fr; gap:clamp(2rem,5vw,4rem); align-items:center; }
.hero h1{ font-size:clamp(2.6rem,6vw,4.2rem); line-height:1.02; letter-spacing:-.01em; margin:.6rem 0 1.1rem; }
.hero .thesis{ font-family:var(--serif); font-style:italic; font-weight:400; font-size:clamp(1.15rem,2vw,1.4rem); color:var(--ink-soft); max-width:34rem; line-height:1.5; }
.hero-actions{ display:flex; flex-wrap:wrap; gap:.9rem; margin-top:2rem; }
.btn{
  font-family:var(--mono); font-size:.8rem; letter-spacing:.03em; text-decoration:none;
  padding:.75rem 1.3rem; border-radius:2px; display:inline-flex; align-items:center; gap:.5rem;
  transition:transform .18s, background .18s, color .18s, border-color .18s;
}
.btn-primary{ background:var(--ink); color:var(--bg); border:1px solid var(--ink); }
.btn-primary:hover{ background:var(--accent); border-color:var(--accent); color:#fff; transform:translateY(-1px); }
.btn-ghost{ border:1px solid var(--line-strong); color:var(--ink); }
.btn-ghost:hover{ border-color:var(--accent); color:var(--accent-ink); transform:translateY(-1px); }

.hero-figure{ position:relative; aspect-ratio:1/1; display:flex; align-items:center; justify-content:center; }
.orbit-canvas{ position:absolute; inset:-18%; width:136%; height:136%; }
.portrait-plate{
  position:relative; width:72%; aspect-ratio:1/1; border-radius:50%; overflow:hidden;
  border:1px solid var(--line-strong); box-shadow:0 1.5rem 3rem -1.5rem rgba(20,15,10,.35);
}
.portrait-plate img{ width:100%; height:100%; object-fit:cover; }

.trust{ border-top:1px solid var(--line); border-bottom:1px solid var(--line); padding:1.4rem 0; }
.trust .container{ display:flex; align-items:center; gap:clamp(1.4rem,4vw,3rem); flex-wrap:wrap; }
.trust-label{ font-family:var(--mono); font-size:.68rem; letter-spacing:.1em; text-transform:uppercase; color:var(--ink-faint); white-space:nowrap; }
.trust-logos{ display:flex; align-items:center; gap:clamp(1.4rem,4vw,2.6rem); flex-wrap:wrap; }
.trust-logos img{ height:22px; width:auto; max-width:96px; object-fit:contain; opacity:.55; filter:grayscale(1); transition:opacity .2s, filter .2s; }
.trust-logos img.logo-boost{ height:33px; }
.trust-logos img:hover{ opacity:1; filter:grayscale(0); }

/* ---------- generic section rhythm ---------- */
.block{ padding:clamp(3.5rem,7vw,5.5rem) 0; }
.block + .block{ border-top:1px solid var(--line); }
.block-tint{ background:var(--surface); }

/* ---------- about ---------- */
.about-grid{ display:grid; grid-template-columns:.6fr 1fr; gap:clamp(2rem,5vw,4rem); align-items:start; }
.about-grid p{ font-size:1.05rem; color:var(--ink-soft); }
.about-grid p + p{ margin-top:1rem; }

/* ---------- work / projects ---------- */
.work-row{ display:grid; grid-template-columns:1fr 1fr; gap:clamp(2rem,5vw,3.5rem); align-items:center; padding:clamp(2.5rem,5vw,3.5rem) 0; border-top:1px solid var(--line); }
.work-row.rev .work-media{ order:2; }
.work-row.rev .work-copy{ order:1; }
.work-copy h3{ font-size:1.6rem; margin-bottom:.75rem; }
.work-copy p{ color:var(--ink-soft); }
.work-media{ border-radius:4px; overflow:hidden; border:1px solid var(--line); background:var(--surface-2); }
.work-media video{ width:100%; display:block; }

/* ---------- featured work (PhysicsCode demo) ---------- */
.work-feature{ padding-bottom:clamp(2.5rem,5vw,3.5rem); }
.feature-head{ display:grid; grid-template-columns:.8fr 1.2fr; gap:clamp(1.5rem,5vw,3.5rem); align-items:end; margin-bottom:clamp(1.5rem,3vw,2.25rem); }
.feature-head h3{ font-size:clamp(1.9rem,3.4vw,2.6rem); line-height:1.08; margin:.5rem 0 0; }
.feature-head p{ color:var(--ink-soft); }
.demo{ --glow-a:color-mix(in srgb, var(--accent) 20%, transparent); --glow-b:color-mix(in srgb, var(--accent-2) 16%, transparent); --grid:color-mix(in srgb, var(--ink) 7%, transparent); }
.stage{
  position:relative; isolation:isolate; overflow:hidden;
  padding:clamp(.75rem,3vw,3rem); border:1px solid var(--line); border-radius:8px;
  background:
    radial-gradient(60% 70% at 15% 0%, var(--glow-a), transparent 70%),
    radial-gradient(55% 65% at 90% 100%, var(--glow-b), transparent 70%),
    var(--surface-2);
}
.stage::before{
  content:''; position:absolute; inset:0; z-index:-1;
  background-image:linear-gradient(var(--grid) 1px, transparent 1px), linear-gradient(90deg, var(--grid) 1px, transparent 1px);
  background-size:32px 32px;
  -webkit-mask-image:radial-gradient(ellipse 80% 70% at 50% 45%, #000 30%, transparent 80%);
  mask-image:radial-gradient(ellipse 80% 70% at 50% 45%, #000 30%, transparent 80%);
}
/* as wide as the stage allows, but never taller than the viewport below the nav */
.screen-fit{ width:min(100%, calc((100svh - var(--nav-h) - 5rem) * 1624 / 1150)); margin:0 auto; }
/* the recording has black margins around the terminal window; crop them away */
.screen{
  position:relative; overflow:hidden; aspect-ratio:1624/1150; border-radius:6px; background:#fff;
  box-shadow:0 0 0 1px rgba(25,28,42,.1), 0 2px 6px rgba(25,28,42,.08), 0 24px 48px -12px rgba(25,28,42,.3), 0 60px 120px -30px rgba(27,114,173,.35);
}
.screen video{ position:absolute; left:-5.4187%; top:-5.2174%; width:110.837%; height:auto; max-width:none; }
.screen-ui{ position:absolute; right:.8rem; bottom:.9rem; display:flex; align-items:center; gap:.5rem; opacity:0; transform:translateY(4px); transition:opacity .2s, transform .2s; }
.screen:hover .screen-ui, .screen:focus-within .screen-ui, .screen.paused .screen-ui{ opacity:1; transform:none; }
.screen-ui button, .screen-ui span{
  font-family:var(--mono); font-size:.72rem; min-height:2rem; padding:0 .8rem; border:0; border-radius:999px;
  background:rgba(12,14,22,.74); color:#fff; display:inline-flex; align-items:center;
  -webkit-backdrop-filter:blur(10px); backdrop-filter:blur(10px);
}
.screen-ui button{ cursor:pointer; }
.screen-ui button:hover{ background:rgba(12,14,22,.9); }
.screen-ui button:focus-visible{ outline:2px solid var(--accent); outline-offset:2px; }
.screen-progress{ position:absolute; left:0; right:0; bottom:0; height:3px; background:rgba(25,28,42,.08); }
.screen-progress i{ display:block; height:100%; width:0; background:#1B72AD; transition:width .25s linear; }
.demo figcaption{ margin-top:1rem; text-align:center; font-family:var(--mono); font-size:.74rem; color:var(--ink-faint); }

/* ---------- dual column (career / talks) ---------- */
.dual{ display:grid; grid-template-columns:1fr 1fr; gap:clamp(2rem,5vw,4rem); }
.dual h3{ font-size:1.05rem; font-family:var(--mono); text-transform:uppercase; letter-spacing:.06em; font-weight:500; color:var(--ink-faint); margin-bottom:1.4rem; }
.record{ list-style:none; }
.record li{ display:flex; align-items:center; gap:.9rem; padding:.85rem 0; border-top:1px solid var(--line); }
.record li:first-child{ border-top:none; padding-top:0; }
.record .r-logo{ height:26px; width:38px; object-fit:contain; flex-shrink:0; }
.record .r-logo.logo-boost{ height:39px; width:57px; }
.record .r-body{ flex:1; min-width:0; }
.record .r-role{ font-weight:600; font-size:.94rem; }
.record .r-extra{ font-family:var(--mono); font-size:.72rem; color:var(--ink-faint); margin-top:.15rem; }
.record .r-date{ font-family:var(--mono); font-size:.72rem; color:var(--ink-faint); white-space:nowrap; text-align:right; }
.record .r-badge{ font-family:var(--mono); font-size:.62rem; text-transform:uppercase; letter-spacing:.05em; padding:.15rem .4rem; border-radius:2px; text-decoration:none; margin-left:.4rem; }
.badge-talk{ background:var(--accent-soft); color:var(--accent-ink); }
.badge-poster{ background:var(--surface-2); color:var(--ink-soft); border:1px solid var(--line-strong); }

/* ---------- grants & awards ---------- */
.grants{ list-style:none; }
.grants li{ display:flex; align-items:baseline; gap:1.1rem; padding:.85rem 0; border-top:1px solid var(--line); }
.grants li:first-child{ border-top:none; padding-top:0; }
.g-amt{ font-family:var(--mono); font-weight:600; color:var(--accent-ink); font-size:.9rem; min-width:5.25rem; flex-shrink:0; }
.g-desc{ color:var(--ink-soft); font-size:.9rem; }

/* ---------- publications ---------- */
.pub-cols{ display:grid; grid-template-columns:1fr 1fr; gap:0 clamp(2rem,5vw,4rem); align-items:start; }
.pub-cat{ margin-top:2.75rem; }
.pub-cat:first-child{ margin-top:0; }
.pub-cat > .eyebrow{ display:block; margin-bottom:.9rem; }
.pub-row{ display:grid; grid-template-columns:2rem 1fr; gap:1rem; padding:.9rem 0; border-top:1px solid var(--line); }
.pub-cat ul{ list-style:none; }
.pub-cat li:first-child .pub-row{ border-top:none; padding-top:0; }
.pub-num{ font-family:var(--mono); color:var(--ink-faint); font-size:.85rem; padding-top:.1rem; }
.pub-title{ font-size:.98rem; }
.pub-meta{ color:var(--ink-faint); font-size:.85rem; margin-top:.2rem; }
.pub-links{ margin-top:.5rem; display:flex; gap:.5rem; flex-wrap:wrap; }

/* ---------- review ---------- */
.pill-list{ list-style:none; display:flex; flex-wrap:wrap; gap:.55rem; }

/* ---------- closing / contact ---------- */
.closing{ background:var(--ink); color:var(--bg); position:relative; overflow:hidden; }
.closing::before{
  content:''; position:absolute; inset:0;
  background:radial-gradient(60% 90% at 15% 20%, color-mix(in srgb, var(--accent) 26%, transparent), transparent 60%);
}
.closing .container{ position:relative; padding:clamp(4rem,9vw,7rem) 0; text-align:center; }
.closing h2{ color:var(--bg); font-size:clamp(1.9rem,4.5vw,2.8rem); max-width:34rem; margin:0 auto 1.5rem; }
.closing .btn-primary{ background:var(--accent); border-color:var(--accent); color:#fff; }
.closing .btn-primary:hover{ background:var(--bg); border-color:var(--bg); color:var(--ink); }

footer{ padding:2.5rem 0; }
footer .container{ display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:1rem; }
footer, footer a{ font-family:var(--mono); font-size:.72rem; color:var(--ink-faint); text-decoration:none; }
footer a:hover{ color:var(--accent-ink); }

@media (max-width:860px){
  .hero-grid{ grid-template-columns:1fr; }
  .hero-figure{ max-width:16rem; margin:0 auto; }
  .about-grid{ grid-template-columns:1fr; }
  .work-row, .work-row.rev{ grid-template-columns:1fr; }
  .feature-head{ grid-template-columns:1fr; align-items:start; }
  .work-row.rev .work-media, .work-row.rev .work-copy{ order:initial; }
  .dual{ grid-template-columns:1fr; gap:2.5rem; }
  .pub-cols{ grid-template-columns:1fr; }
  .pub-col + .pub-col{ margin-top:2.75rem; }
  .grants li{ flex-direction:column; gap:.2rem; }
}
@media (prefers-reduced-motion: reduce){
  html{ scroll-behavior:auto; }
}
</style>
</head>
<body>

<nav class="nav">
  <div class="container">
    <a class="nav-mark" href="#top">Mohsen Sadr<em>.</em></a>
    <ul class="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#work">Work</a></li>
      <li><a href="#career">Career</a></li>
      <li><a href="#publications">Publications</a></li>
      <li><a href="#talks">Talks</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <div class="nav-ext">
      <a href="https://www.linkedin.com/in/mohsensadr/" target="_blank" rel="noreferrer">LinkedIn</a>
      <a href="https://github.com/mohsensadr" target="_blank" rel="noreferrer">GitHub</a>
      <a href="https://scholar.google.de/citations?user=YWJ0prAAAAAJ&hl=en&oi=ao" target="_blank" rel="noreferrer">Scholar</a>
      <a href="https://orcid.org/0000-0003-0241-8163" target="_blank" rel="noreferrer">ORCID</a>
      <a href="CV.pdf">CV &darr;</a>
    </div>
  </div>
</nav>

<main id="top">
  <header class="hero">
    <div class="container hero-grid">
      <div>
        <p class="kicker">Applied Mathematics &rarr; Agentic AI</p>
        <h1>Mohsen&nbsp;Sadr</h1>
        <p class="thesis">Applied mathematician building physics-based agentic AI that delivers solutions for the fusion energy and space industries.</p>
        <div class="hero-actions">
          <a class="btn btn-primary" href="#work">See the work &rarr;</a>
          <a class="btn btn-ghost" href="mailto:mohsen.sadr@icloud.com">Get in touch</a>
        </div>
      </div>
      <div class="hero-figure">
        <canvas class="orbit-canvas" id="orbitCanvas" aria-hidden="true"></canvas>
        <div class="portrait-plate">
          <img src="profile2_circle2.png" alt="Portrait of Mohsen Sadr">
        </div>
      </div>
    </div>
  </header>

  <div class="trust">
    <div class="container">
      <span class="trust-label">Built at / with</span>
      <div class="trust-logos">
        <img class="logo-boost" src="logos/paidynamics.png" alt="PAI Dynamics">
        <img src="logos/mit.png" alt="MIT">
        <img class="logo-boost" src="logos/psi.png" alt="Paul Scherrer Institute">
        <img src="logos/epfl.png" alt="EPFL">
        <img src="logos/rwth.png" alt="RWTH Aachen">
      </div>
    </div>
  </div>

  <section id="about" class="block">
    <div class="container">
      <div class="about-grid">
        <p class="eyebrow">About</p>
        <div>
          <p>I'm an applied mathematician and the founder of <a class="link" href="https://paidynamics.ch" target="_blank" rel="noreferrer">PAI Dynamics</a>, building physics-based agentic AI that delivers solutions for the fusion energy and space industries.</p>
          <p>Before founding the startup, I spent a decade building high-performance simulation and machine-learning software at MIT, the Paul Scherrer Institute, and the Swiss Plasma Center (EPFL) for national research programs.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="work" class="block block-tint">
    <div class="container">
      <div class="section-head"><h2>Selected work</h2><span class="idx">03 shipped</span></div>

      <div class="work-list">
        <div class="work-feature">
          <div class="feature-head">
            <div>
              <p class="kicker">Flagship</p>
              <h3>PhysicsCode</h3>
              <div class="chip-row">
                <a class="chip" href="https://www.physicscode.ai" target="_blank" rel="noreferrer">Try PhysicsCode</a>
                <a class="chip" href="https://github.com/PAIdynamics/code" target="_blank" rel="noreferrer">GitHub</a>
              </div>
            </div>
            <p>A physics-aware agentic coding assistant for simulation and engineering software. It pairs frontier LLMs with domain knowledge of numerical methods, solver architectures, and HPC codebases &mdash; so scientists and engineers can iterate on simulation code through natural-language prompts.</p>
          </div>
          <figure class="demo">
            <div class="stage">
              <div class="screen-fit">
                <div class="screen" id="pcScreen">
                  <video src="https://www.physicscode.ai/media/physicscode-cli.mp4" muted loop playsinline preload="metadata" disablepictureinpicture disableremoteplayback aria-label="PhysicsCode answering a question about charge deposition in the IPPL codebase"></video>
                  <div class="screen-ui">
                    <span aria-hidden="true">1.45&times;</span>
                    <button type="button" id="pcToggle" aria-label="Play demo">Play</button>
                  </div>
                  <div class="screen-progress" aria-hidden="true"><i id="pcProgress"></i></div>
                </div>
              </div>
            </div>
            <figcaption>A real session: PhysicsCode explains charge deposition in the IPPL particle-in-cell code.</figcaption>
          </figure>
        </div>

        <div class="work-row rev">
          <div class="work-copy">
            <h3>ORB5X</h3>
            <p>A performance-portable rewrite of the ORB5 gyrokinetic particle-in-cell code in modern C++17 with Kokkos &mdash; global, electromagnetic, multi-species, for first-principles simulation of turbulence, transport, and energetic-particle dynamics in toroidal plasmas. Portable from laptops to NVIDIA/AMD GPU supercomputers.</p>
            <div class="chip-row">
              <a class="chip" href="https://paidynamics.ch/orb5x/" target="_blank" rel="noreferrer">ORB5X site</a>
              <a class="chip" href="https://orb5x-docs.pages.dev/" target="_blank" rel="noreferrer">Documentation</a>
              <a class="chip" href="https://arxiv.org/abs/2607.17363" target="_blank" rel="noreferrer">Paper</a>
            </div>
          </div>
          <div class="work-media">
            <video src="https://www.paidynamics.ch/videos/potsc_torus-plasma-web.mp4" muted loop playsinline preload="metadata" disablepictureinpicture disableremoteplayback></video>
          </div>
        </div>

        <div class="work-row">
          <div class="work-copy">
            <h3>Non-equilibrium multiphase flows</h3>
            <p>A stochastic process for short- and long-range interactions of monatomic particles that satisfies the kinetic equation up to desired moments, with cost scaling linearly in particle count. Implemented in <a class="link" href="https://github.com/piclas-framework/piclas" target="_blank" rel="noreferrer">PICLas</a>.</p>
            <div class="chip-row">
              <a class="chip" href="https://doi.org/10.1017/jfm.2021.461" target="_blank" rel="noreferrer">JFM paper</a>
              <a class="chip" href="https://doi.org/10.1016/j.jcp.2018.11.005" target="_blank" rel="noreferrer">JCP paper</a>
              <a class="chip" href="https://doi.org/10.1063/1.5004409" target="_blank" rel="noreferrer">POF paper</a>
              <a class="chip" href="https://github.com/mohsensadr/Monte-Carlo-Particle-Method" target="_blank" rel="noreferrer">Code</a>
            </div>
          </div>
          <div class="work-media">
            <video src="spinodal_4.mp4" muted loop playsinline preload="metadata" disablepictureinpicture disableremoteplayback></video>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="career" class="block">
    <div class="container">
      <div class="section-head"><h2>Career</h2><span class="idx">2013 &ndash; present</span></div>
      <div class="dual">
        <div>
          <h3>Experience</h3>
          <ul class="record">
            <li><img class="r-logo logo-boost" src="logos/paidynamics.png" alt="PAI Dynamics"><div class="r-body"><div class="r-role">Founder</div></div><div class="r-date tnum">2026 &ndash;</div></li>
            <li><img class="r-logo logo-boost" src="logos/psi.png" alt="PSI"><div class="r-body"><div class="r-role">Founder Fellow</div></div><div class="r-date tnum">2026 &ndash;</div></li>
            <li><img class="r-logo" src="logos/mit.png" alt="MIT"><div class="r-body"><div class="r-role">Research Affiliate</div></div><div class="r-date tnum">2025 &ndash;</div></li>
            <li><img class="r-logo logo-boost" src="logos/psi.png" alt="PSI"><div class="r-body"><div class="r-role">Scientist</div></div><div class="r-date tnum">2023&ndash;25</div></li>
            <li><img class="r-logo" src="logos/mit.png" alt="MIT"><div class="r-body"><div class="r-role">Fellow</div></div><div class="r-date tnum">2021&ndash;23</div></li>
            <li><img class="r-logo" src="logos/epfl.png" alt="EPFL"><div class="r-body"><div class="r-role">Scientific Collaborator</div></div><div class="r-date tnum">2020&ndash;21</div></li>
          </ul>
        </div>
        <div>
          <h3>Education</h3>
          <ul class="record">
            <li><img class="r-logo" src="logos/rwth.png" alt="RWTH Aachen"><div class="r-body"><div class="r-role">PhD, Applied &amp; Computational Mathematics</div></div><div class="r-date tnum">2020</div></li>
            <li><img class="r-logo" src="logos/rwth.png" alt="RWTH Aachen"><div class="r-body"><div class="r-role">MSc, Simulation Sciences</div></div><div class="r-date tnum">2017</div></li>
            <li><img class="r-logo" src="logos/toosi.png" alt="KN Toosi University of Technology"><div class="r-body"><div class="r-role">BSc, Mechanical Engineering</div></div><div class="r-date tnum">2013</div></li>
          </ul>
          <h3 style="margin-top:2.5rem">Grants &amp; awards</h3>
          <ul class="grants">
            <li><span class="g-amt tnum">8,600 h</span><span class="g-desc">EuroHPC JU compute allocation for ORB5X, 2026</span></li>
            <li><span class="g-amt tnum">CHF 10k</span><span class="g-desc">Venture Kick Stage 1, PAI Dynamics, 2026</span></li>
            <li><span class="g-amt tnum">CHF 100k</span><span class="g-desc">PSI / QBIT Capital Founder Fellowship, 2026</span></li>
            <li><span class="g-amt tnum">&euro;1.2m</span><span class="g-desc">EUROfusion / SNSF consortium project, 2021</span></li>
            <li><span class="g-amt tnum">&euro;100k</span><span class="g-desc">Walter Benjamin scholarship, German Research Foundation (DFG), 2020</span></li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <section id="publications" class="block block-tint">
    <div class="container">
      <div class="section-head"><h2>Publications</h2><span class="idx tnum">21 papers</span></div>

      <div class="pub-cols">
      <div class="pub-col">
      <div class="pub-cat">
        <span class="eyebrow">AI for scientific software</span>
        <ul>
          <li><div class="pub-row"><span class="pub-num tnum">01</span><div><p class="pub-title">Nobile, Adelmann, Sadr &mdash; &ldquo;Retrieval-augmented generation for scientific code understanding&rdquo;</p><p class="pub-meta">arXiv:2609.12190 &middot; 2026</p><div class="pub-links"><a class="chip" href="https://arxiv.org/abs/2609.12190" target="_blank" rel="noreferrer">Preprint</a></div></div></div></li>
        </ul>
      </div>

      <div class="pub-cat">
        <span class="eyebrow">Simulation of plasma / fluid</span>
        <ul>
          <li><div class="pub-row"><span class="pub-num tnum">02</span><div><p class="pub-title">Sadr, Lanti, Mishchenko, Wang, Villard &mdash; &ldquo;ORB5X: a performance-portable global electromagnetic gyrokinetic PIC code in C++/Kokkos built using Agentic AI&rdquo;</p><p class="pub-meta">arXiv:2607.17363 &middot; 2026</p><div class="pub-links"><a class="chip" href="https://arxiv.org/abs/2607.17363" target="_blank" rel="noreferrer">Preprint</a><a class="chip" href="https://paidynamics.ch/orb5x/" target="_blank" rel="noreferrer">ORB5X site</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">03</span><div><p class="pub-title">Zampetakis, Ammann, Bi, Biddiscombe, Calvo, Jolly, Klapproth, Liemen, Muralikrishnan, Rogers, Sadr, Thompson, Adelmann &mdash; &ldquo;OPALX: a performance-portable framework for particle accelerator simulations&rdquo;</p><p class="pub-meta">arXiv:2611.00124 &middot; 2026</p><div class="pub-links"><a class="chip" href="https://arxiv.org/abs/2611.00124" target="_blank" rel="noreferrer">Preprint</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">04</span><div><p class="pub-title">Sadr, Mishchenko, Hayward-Schneider, Koenies, Bottino, Biancalani, Donnel, Lanti, Villard &mdash; &ldquo;Linear and nonlinear excitation of TAE modes by external electromagnetic perturbations using ORB5&rdquo;</p><p class="pub-meta">Plasma Physics and Controlled Fusion, 64, 085010 &middot; 2022</p><div class="pub-links"><a class="chip" href="https://iopscience.iop.org/article/10.1088/1361-6587/ac73eb" target="_blank" rel="noreferrer">Open access</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">05</span><div><p class="pub-title">Donnel, Cazabonne, Villard, Brunner, Coda, Decker, Murugappan, Sadr &mdash; &ldquo;Quasilinear treatment of wave&ndash;particle interactions in the electron cyclotron range and its implementation in a gyrokinetic code&rdquo;</p><p class="pub-meta">Plasma Physics and Controlled Fusion, 63, 064001 &middot; 2021</p><div class="pub-links"><a class="chip" href="https://iopscience.iop.org/article/10.1088/1361-6587/abf53f" target="_blank" rel="noreferrer">Open access</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">06</span><div><p class="pub-title">Farazi, Sadr, Kang, Schiemann, Vorobiev, Scherer, Pitsch &mdash; &ldquo;Resolved simulations of single char particle combustion in a laminar flow field&rdquo;</p><p class="pub-meta">Fuel, 201, 15&ndash;28 &middot; 2017</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1016/j.fuel.2016.11.011" target="_blank" rel="noreferrer">Elsevier</a></div></div></div></li>
        </ul>
      </div>

      <div class="pub-cat">
        <span class="eyebrow">Modelling in kinetic theory</span>
        <ul>
          <li><div class="pub-row"><span class="pub-num tnum">07</span><div><p class="pub-title">Mies, Sadr, Torrilhon &mdash; &ldquo;An efficient jump-diffusion approximation of the Boltzmann equation&rdquo;</p><p class="pub-meta">Journal of Computational Physics, 490, 112308 &middot; 2023</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1016/j.jcp.2023.112308" target="_blank" rel="noreferrer">Elsevier</a><a class="chip" href="https://arxiv.org/abs/2112.08362" target="_blank" rel="noreferrer">Preprint</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">08</span><div><p class="pub-title">Sadr, Pfeiffer, Gorji &mdash; &ldquo;Fokker&ndash;Planck&ndash;Poisson kinetics: multi-phase flow beyond equilibrium&rdquo;</p><p class="pub-meta">Journal of Fluid Mechanics, 920, A46 &middot; 2021</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1017/jfm.2021.461" target="_blank" rel="noreferrer">CUP</a><a class="chip" href="https://arxiv.org/abs/2308.05580" target="_blank" rel="noreferrer">Preprint</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">09</span><div><p class="pub-title">Sadr, Wang, Gorji &mdash; &ldquo;Coupling kinetic and continuum using data-driven maximum entropy distribution&rdquo;</p><p class="pub-meta">Journal of Computational Physics, 444, 110542 &middot; 2021</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1016/j.jcp.2021.110542" target="_blank" rel="noreferrer">Elsevier</a><a class="chip" href="https://arxiv.org/abs/2308.05672" target="_blank" rel="noreferrer">Preprint</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">10</span><div><p class="pub-title">Sadr, Gorji &mdash; &ldquo;Treatment of long-range interactions arising in the Enskog&ndash;Vlasov description of dense fluids&rdquo;</p><p class="pub-meta">Journal of Computational Physics, 378, 129&ndash;142 &middot; 2019</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1016/j.jcp.2018.11.005" target="_blank" rel="noreferrer">Elsevier</a><a class="chip" href="https://arxiv.org/abs/2308.05845" target="_blank" rel="noreferrer">Preprint</a><a class="chip" href="https://github.com/mohsensadr/Monte-Carlo-Particle-Method" target="_blank" rel="noreferrer">Code</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">11</span><div><p class="pub-title">Sadr, Gorji &mdash; &ldquo;A continuous stochastic model for non-equilibrium dense gases&rdquo;</p><p class="pub-meta">Physics of Fluids, 29, 122007 &middot; 2017</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1063/1.5004409" target="_blank" rel="noreferrer">AIP</a><a class="chip" href="https://arxiv.org/abs/2308.05117" target="_blank" rel="noreferrer">Preprint</a><a class="chip" href="https://github.com/mohsensadr/Monte-Carlo-Particle-Method" target="_blank" rel="noreferrer">Code</a></div></div></div></li>
        </ul>
      </div>

      </div>
      <div class="pub-col">
      <div class="pub-cat">
        <span class="eyebrow">Variance reduction</span>
        <ul>
          <li><div class="pub-row"><span class="pub-num tnum">12</span><div><p class="pub-title">Windhab, Adelmann, Sadr &mdash; &ldquo;VR-PIC: an entropic variance-reduction method for particle-in-cell solutions of the Vlasov&ndash;Poisson equation&rdquo;</p><p class="pub-meta">Journal of Computational Physics, 571, 115637 &middot; 2027</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1016/j.jcp.2026.115637" target="_blank" rel="noreferrer">Elsevier</a><a class="chip" href="https://doi.org/10.48550/arXiv.2602.15041" target="_blank" rel="noreferrer">Preprint</a><a class="chip" href="https://github.com/mohsensadr/VRPIC" target="_blank" rel="noreferrer">Code</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">13</span><div><p class="pub-title">Sadr, Hadjiconstantinou &mdash; &ldquo;A variance-reduced direct Monte Carlo simulation method for solving the Boltzmann equation over a wide range of rarefaction&rdquo;</p><p class="pub-meta">Journal of Computational Physics, 472, 111677 &middot; 2023</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1016/j.jcp.2022.111677" target="_blank" rel="noreferrer">Elsevier</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">14</span><div><p class="pub-title">Sadr, Hadjiconstantinou &mdash; &ldquo;Variance reduced particle solution of the Fokker&ndash;Planck equation with application to rarefied gas and plasma dynamics&rdquo;</p><p class="pub-meta">Journal of Computational Physics, 492, 112402 &middot; 2023</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1016/j.jcp.2023.112402" target="_blank" rel="noreferrer">Elsevier</a></div></div></div></li>
        </ul>
      </div>

      <div class="pub-cat">
        <span class="eyebrow">Data-driven modelling</span>
        <ul>
          <li><div class="pub-row"><span class="pub-num tnum">15</span><div><p class="pub-title">Sadr, Tohme, Youcef-Toumi &mdash; &ldquo;Data-driven discovery of PDEs via the adjoint method&rdquo;</p><p class="pub-meta">Transactions on Machine Learning Research &middot; 2025</p><div class="pub-links"><a class="chip" href="https://openreview.net/forum?id=Az3mJ4d1eT" target="_blank" rel="noreferrer">OpenReview</a><a class="chip" href="https://github.com/mohsensadr/DiscoverPDEAdjoint" target="_blank" rel="noreferrer">Code</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">16</span><div><p class="pub-title">Tohme, Sadr, Youcef-Toumi, Hadjiconstantinou &mdash; &ldquo;MESSY estimation: maximum-entropy based stochastic and symbolic density estimation&rdquo;</p><p class="pub-meta">Transactions on Machine Learning Research &middot; 2024</p><div class="pub-links"><a class="chip" href="https://openreview.net/forum?id=Y2ru0LuQeS" target="_blank" rel="noreferrer">OpenReview</a><a class="chip" href="https://github.com/mohsensadr/MESSY" target="_blank" rel="noreferrer">Code</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">17</span><div><p class="pub-title">Tohme, Khojasteh, Sadr, Meyer, Youcef-Toumi &mdash; &ldquo;ISR: invertible symbolic regression&rdquo;</p><p class="pub-meta">arXiv:2405.06848 &middot; 2024</p><div class="pub-links"><a class="chip" href="https://arxiv.org/abs/2405.06848" target="_blank" rel="noreferrer">Preprint</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">18</span><div><p class="pub-title">Sadr, Torrilhon, Gorji &mdash; &ldquo;Gaussian process regression for maximum entropy distribution&rdquo;</p><p class="pub-meta">Journal of Computational Physics, 418, 109644 &middot; 2020</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1016/j.jcp.2020.109644" target="_blank" rel="noreferrer">Elsevier</a></div></div></div></li>
        </ul>
      </div>

      <div class="pub-cat">
        <span class="eyebrow">Optimal transport</span>
        <ul>
          <li><div class="pub-row"><span class="pub-num tnum">19</span><div><p class="pub-title">Sadr, Mohajerin Esfahani, Gorji &mdash; &ldquo;Optimal transportation by orthogonal coupling dynamics&rdquo;</p><p class="pub-meta">SIAM Journal on Scientific Computing, 48 (5), C1298&ndash;C1326 &middot; 2026</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1137/25M1734555" target="_blank" rel="noreferrer">SIAM</a><a class="chip" href="https://arxiv.org/abs/2410.08060" target="_blank" rel="noreferrer">Preprint</a><a class="chip" href="https://github.com/mohsensadr/OCD" target="_blank" rel="noreferrer">Code</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">20</span><div><p class="pub-title">Sadr, Gorji &mdash; &ldquo;Collision-based dynamics for multi-marginal optimal transport&rdquo;</p><p class="pub-meta">arXiv:2412.16385 &middot; 2025</p><div class="pub-links"><a class="chip" href="https://arxiv.org/abs/2412.16385" target="_blank" rel="noreferrer">Preprint</a><a class="chip" href="https://github.com/mohsensadr/collisional_ot" target="_blank" rel="noreferrer">Code</a></div></div></div></li>
          <li><div class="pub-row"><span class="pub-num tnum">21</span><div><p class="pub-title">Sadr, Hadjiconstantinou, Gorji &mdash; &ldquo;Wasserstein-penalized entropy closure: a use case for stochastic particle methods&rdquo;</p><p class="pub-meta">Journal of Computational Physics &middot; 2024</p><div class="pub-links"><a class="chip" href="https://doi.org/10.1016/j.jcp.2024.113066" target="_blank" rel="noreferrer">Elsevier</a><a class="chip" href="https://arxiv.org/abs/2306.04120" target="_blank" rel="noreferrer">Preprint</a></div></div></div></li>
        </ul>
      </div>
      </div>
      </div>
    </div>
  </section>

  <section id="talks" class="block">
    <div class="container">
      <div class="section-head"><h2>Talks &amp; teaching</h2><span class="idx">2017 &ndash; 2026</span></div>
      <div class="dual">
        <div>
          <h3>Talks</h3>
          <ul class="record">
            <li><div class="r-body"><div class="r-role">TSVV10 Meeting</div><div class="r-extra">EUROfusion, online</div></div><div class="r-date tnum">Jul 2026</div></li>
            <li><div class="r-body"><div class="r-role">Particles, Flows &amp; Maps for Sampling Complex Distributions</div><div class="r-extra">Lausanne, Switzerland <a class="r-badge badge-poster" href="presentations/EPFL_Poster_2025_Collisional_OT.pdf" target="_blank" rel="noreferrer">poster</a></div></div><div class="r-date tnum">Nov 2025</div></li>
            <li><div class="r-body"><div class="r-role">5th Mathematical &amp; Scientific Machine Learning</div><div class="r-extra">Naples, Italy <a class="r-badge badge-poster" href="presentations/MSML2025_Naples_poster.pdf" target="_blank" rel="noreferrer">poster</a></div></div><div class="r-date tnum">Aug 2025</div></li>
            <li><div class="r-body"><div class="r-role">30th Biennial Numerical Analysis Conference</div><div class="r-extra">Glasgow, UK <a class="r-badge badge-talk" href="presentations/30th_Biennial_Numerical_Analysis_Conference_talk.pdf" target="_blank" rel="noreferrer">talk</a></div></div><div class="r-date tnum">Jun 2025</div></li>
            <li><div class="r-body"><div class="r-role">Swiss Plasma Center</div><div class="r-extra">EPFL &mdash; invited seminar</div></div><div class="r-date tnum">Apr 2025</div></li>
            <li><div class="r-body"><div class="r-role">CSD Scientific Retreat</div><div class="r-extra">Paul Scherrer Institute &mdash; invited talk</div></div><div class="r-date tnum">Mar 2024</div></li>
            <li><div class="r-body"><div class="r-role">Machine Learning Seminar Series</div><div class="r-extra">Paul Scherrer Institute &mdash; invited talk</div></div><div class="r-date tnum">Apr 2024</div></li>
            <li><div class="r-body"><div class="r-role">Symposium of Center for Computational Science &amp; Technology</div><div class="r-extra">MIT &mdash; invited talk</div></div><div class="r-date tnum">Mar 2023</div></li>
            <li><div class="r-body"><div class="r-role">4th Mathematical &amp; Scientific Machine Learning</div><div class="r-extra">Providence, USA <a class="r-badge badge-poster" href="presentations/MLML2023_ICERM_poster.pdf" target="_blank" rel="noreferrer">poster</a></div></div><div class="r-date tnum">Jun 2023</div></li>
            <li><div class="r-body"><div class="r-role">19th European Fusion Theory Conference</div><div class="r-extra">Virtual <a class="r-badge badge-poster" href="presentations/EFTC_antenna_poster.pdf" target="_blank" rel="noreferrer">poster</a></div></div><div class="r-date tnum">Oct 2021</div></li>
            <li><div class="r-body"><div class="r-role">Swiss Plasma Center</div><div class="r-extra">EPFL &mdash; invited seminar</div></div><div class="r-date tnum">Apr 2020</div></li>
            <li><div class="r-body"><div class="r-role">9th Int'l Congress on Industrial and Applied Mathematics</div><div class="r-extra">Valencia, Spain <a class="r-badge badge-poster" href="presentations/ICIAM_poster.pdf" target="_blank" rel="noreferrer">poster</a></div></div><div class="r-date tnum">Jul 2019</div></li>
            <li><div class="r-body"><div class="r-role">10th Int'l Conference on Multiphase Flow</div><div class="r-extra">Rio de Janeiro, Brazil <a class="r-badge badge-talk" href="presentations/MultiphaseFlows_talk.pdf" target="_blank" rel="noreferrer">talk</a></div></div><div class="r-date tnum">May 2019</div></li>
            <li><div class="r-body"><div class="r-role">Mathematics Institute of Computational Science and Engineering (MATHICSE)</div><div class="r-extra">EPFL &mdash; invited seminar</div></div><div class="r-date tnum">Jul 2019</div></li>
            <li><div class="r-body"><div class="r-role">3rd European Conference on Non-Equilibrium Gas Flows</div><div class="r-extra">Strasbourg, France <a class="r-badge badge-talk" href="presentations/NEGF_2018_talk.pdf" target="_blank" rel="noreferrer">talk</a></div></div><div class="r-date tnum">Feb 2018</div></li>
            <li><div class="r-body"><div class="r-role">Institute of Fluid Dynamics</div><div class="r-extra">ETH Zurich &mdash; invited seminar</div></div><div class="r-date tnum">May 2018</div></li>
            <li><div class="r-body"><div class="r-role">Institute of Fluid Dynamics</div><div class="r-extra">ETH Zurich &mdash; invited seminar</div></div><div class="r-date tnum">Aug 2017</div></li>
          </ul>
        </div>
        <div>
          <h3>Teaching</h3>
          <ul class="record">
            <li><img class="r-logo" src="logos/eth.png" alt="ETH Zurich"><div class="r-body"><div class="r-role">Introduction to Computational Physics</div><div class="r-extra">ETH Zurich &mdash; stochastic differential equations, multilevel Monte Carlo &middot; slides: <a class="link" href="teaching_slides/SDEs-2026.pdf" target="_blank" rel="noreferrer">SDEs</a>, <a class="link" href="teaching_slides/MLMC-2026.pdf" target="_blank" rel="noreferrer">MLMC</a></div></div><div class="r-date tnum">'26</div></li>
            <li><img class="r-logo" src="logos/eth.png" alt="ETH Zurich"><div class="r-body"><div class="r-role">Introduction to Computational Physics</div><div class="r-extra">ETH Zurich &mdash; Monte Carlo methods &middot; <a class="link" href="teaching_slides/ICP.pdf" target="_blank" rel="noreferrer">slides</a></div></div><div class="r-date tnum">'23&ndash;24</div></li>
            <li><img class="r-logo" src="logos/eth.png" alt="ETH Zurich"><div class="r-body"><div class="r-role">Computational Statistical Physics</div><div class="r-extra">ETH Zurich &mdash; rarefied gas &amp; plasma &middot; <a class="link" href="teaching_slides/CSP.pdf" target="_blank" rel="noreferrer">slides</a></div></div><div class="r-date tnum">'24</div></li>
            <li><img class="r-logo" src="logos/epfl.png" alt="EPFL"><div class="r-body"><div class="r-role">Computational Physics 1 &amp; 2</div><div class="r-extra">EPFL &mdash; advection-diffusion, chaotic systems</div></div><div class="r-date tnum">'20&ndash;21</div></li>
            <li><img class="r-logo" src="logos/rwth.png" alt="RWTH Aachen"><div class="r-body"><div class="r-role">Mathematical Foundations 1&ndash;5</div><div class="r-extra">RWTH Aachen &mdash; numerical methods, linear algebra</div></div><div class="r-date tnum">'17&ndash;19</div></li>
          </ul>

          <h3 style="margin-top:2.5rem">Peer review</h3>
          <ul class="pill-list">
            <li><a class="chip" href="https://www.sciencedirect.com/journal/journal-of-computational-physics" target="_blank" rel="noreferrer">J. Comp. Physics</a></li>
            <li><a class="chip" href="https://pubs.aip.org/aip/pof" target="_blank" rel="noreferrer">Physics of Fluids</a></li>
            <li><a class="chip" href="https://www.nature.com/srep/" target="_blank" rel="noreferrer">Sci. Reports</a></li>
            <li><a class="chip" href="https://www.sciencedirect.com/journal/computer-physics-communications" target="_blank" rel="noreferrer">Comp. Phys. Comm.</a></li>
            <li><a class="chip" href="https://www.sciencedirect.com/journal/communications-in-nonlinear-science-and-numerical-simulation" target="_blank" rel="noreferrer">Nonlinear Sci. &amp; Num. Sim.</a></li>
            <li><a class="chip" href="https://iclr.cc" target="_blank" rel="noreferrer">ICLR</a></li>
            <li><a class="chip" href="https://www.mdpi.com/journal/applsci" target="_blank" rel="noreferrer">Applied Sciences</a></li>
            <li><a class="chip" href="https://link.springer.com/journal/11012" target="_blank" rel="noreferrer">Meccanica</a></li>
            <li><a class="chip" href="https://www.sciencedirect.com/journal/advanced-powder-technology" target="_blank" rel="noreferrer">Adv. Powder Technology</a></li>
            <li><a class="chip" href="https://www.mdpi.com/journal/photonics" target="_blank" rel="noreferrer">Photonics</a></li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <section id="contact" class="closing">
    <div class="container">
      <p class="kicker" style="color:var(--bg)">Let's talk</p>
      <h2>Building physics simulation for the age of agentic AI.</h2>
      <a class="btn btn-primary" href="mailto:mohsen.sadr@icloud.com">mohsen.sadr@icloud.com</a>
    </div>
  </section>
</main>

<footer>
  <div class="container">
    <span>&copy; 2026 Mohsen Sadr</span>
    <span>All rights reserved.</span>
  </div>
</footer>

<script>
(function(){
  var canvas = document.getElementById('orbitCanvas');
  if(!canvas) return;
  var ctx = canvas.getContext('2d');
  var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var dpr = Math.min(window.devicePixelRatio || 1, 2);

  function size(){
    var r = canvas.getBoundingClientRect();
    canvas.width = r.width * dpr;
    canvas.height = r.height * dpr;
  }
  size();
  window.addEventListener('resize', size);

  var accent = getComputedStyle(document.documentElement).getPropertyValue('--accent').trim() || '#1B72AD';
  var line = getComputedStyle(document.documentElement).getPropertyValue('--line-strong').trim() || '#ccc';

  function pathPoint(t, rx, ry, phase){
    return { x: Math.cos(t + phase) * rx, y: Math.sin(t + phase) * ry * 0.62 };
  }

  var markers = [
    { rx: .34, ry: .34, phase: 0.0,  speed: 0.09, gyro: 0.028, gyroSpeed: 1.7 },
    { rx: .34, ry: .34, phase: 2.1,  speed: 0.09, gyro: 0.022, gyroSpeed: -2.1 },
    { rx: .22, ry: .22, phase: 4.0,  speed: -0.13, gyro: 0.02, gyroSpeed: 2.6 },
    { rx: .40, ry: .40, phase: 1.1,  speed: 0.06, gyro: 0.016, gyroSpeed: -1.4 }
  ];

  function draw(t){
    var w = canvas.width, h = canvas.height;
    ctx.clearRect(0,0,w,h);
    var cx = w/2, cy = h/2, R = Math.min(w,h)/2;

    ctx.strokeStyle = line;
    ctx.globalAlpha = 0.35;
    ctx.lineWidth = Math.max(1, dpr);
    [.34, .40, .22].forEach(function(rr){
      ctx.beginPath();
      for(var a=0; a<=Math.PI*2+0.05; a+=0.05){
        var p = { x: Math.cos(a)*rr, y: Math.sin(a)*rr*0.62 };
        var px = cx + p.x*R*2, py = cy + p.y*R*2;
        if(a===0) ctx.moveTo(px,py); else ctx.lineTo(px,py);
      }
      ctx.stroke();
    });
    ctx.globalAlpha = 1;

    markers.forEach(function(m){
      var gc = pathPoint(t*m.speed, m.rx, m.ry, m.phase);
      var gx = cx + gc.x*R*2, gy = cy + gc.y*R*2;
      var gyroAngle = t*m.gyroSpeed;
      var px = gx + Math.cos(gyroAngle)*m.gyro*R*2;
      var py = gy + Math.sin(gyroAngle)*m.gyro*R*2*0.62;

      ctx.beginPath();
      ctx.arc(px, py, 2.1*dpr, 0, Math.PI*2);
      ctx.fillStyle = accent;
      ctx.globalAlpha = 0.85;
      ctx.fill();
      ctx.globalAlpha = 1;
    });
  }

  if(reduce){
    draw(0);
    return;
  }
  function loop(ts){
    draw(ts/1000);
    requestAnimationFrame(loop);
  }
  requestAnimationFrame(loop);
})();
</script>

<script>
(function(){
  var videos = document.querySelectorAll('.work-media video');
  if(!videos.length) return;
  var io = new IntersectionObserver(function(entries){
    entries.forEach(function(entry){
      if(entry.isIntersecting){
        entry.target.play().catch(function(){});
      } else {
        entry.target.pause();
      }
    });
  }, { threshold: 0.5 });
  videos.forEach(function(v){ io.observe(v); });
})();
</script>

<script>
(function(){
  var screen = document.getElementById('pcScreen');
  if(!screen) return;
  var video = screen.querySelector('video');
  var toggle = document.getElementById('pcToggle');
  var progress = document.getElementById('pcProgress');
  var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var pausedByUser = reduce;

  video.playbackRate = 1.45;
  video.addEventListener('play', function(){ video.playbackRate = 1.45; });

  function sync(){
    screen.classList.toggle('paused', video.paused);
    toggle.textContent = video.paused ? 'Play' : 'Pause';
    toggle.setAttribute('aria-label', video.paused ? 'Play demo' : 'Pause demo');
  }
  video.addEventListener('play', sync);
  video.addEventListener('pause', sync);
  video.addEventListener('timeupdate', function(){
    if(video.duration) progress.style.width = (100 * video.currentTime / video.duration) + '%';
  });
  toggle.addEventListener('click', function(){
    pausedByUser = !video.paused;
    if(video.paused) video.play().catch(function(){}); else video.pause();
  });
  sync();

  new IntersectionObserver(function(entries){
    if(pausedByUser) return;
    if(entries[0].isIntersecting) video.play().catch(function(){}); else video.pause();
  }, { threshold: 0.25 }).observe(screen);
})();
</script>

<script>
window.addEventListener('load', function() {
  if (window.location.hash) window.location.hash = '';
});
</script>

</body>
</html>
