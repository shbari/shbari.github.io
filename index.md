---
title: "Sheikh Hefzul Bari"
description: "Specially Appointed Assistant Professor (Research) at Tohoku University studying suspended sediment dynamics, climate change, compound flooding, and river continuum."
---

<!-- Social & SEO Meta Tags -->
<meta property="og:title" content="Sheikh Hefzul Bari | Hydrologist & Researcher">
<meta property="og:description" content="Specially Appointed Assistant Professor (Research) at Tohoku University. Research on suspended sediment dynamics, climate change, and compound flooding.">
<meta property="og:image" content="https://shbari.github.io/images/profile.jpeg">
<meta property="og:url" content="https://shbari.github.io/">
<meta name="twitter:card" content="summary">

<style>
  /* ── LIGHT THEME VARIABLES (PRIMARY DEFAULT) ── */
  :root {
    --bg-color: #ffffff;
    --text-color: #24292e;
    --heading-color: #1f2328;
    --subtext-color: #57606a;
    --link-color: #0366d6;
    --border-color: #e5e7eb;
    --card-bg: #ffffff;
    --card-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
    --card-hover-border: #0366d6;
    --card-hover-shadow: 0 10px 24px rgba(3, 102, 214, 0.12);
    --footer-text: #666666;
  }

  /* ── AUTO DARK MODE SUPPORT ── */
  @media (prefers-color-scheme: dark) {
    :root {
      --bg-color: #0d1117;
      --text-color: #c9d1d9;
      --heading-color: #f0f6fc;
      --subtext-color: #8b949e;
      --link-color: #58a6ff;
      --border-color: #262c34;
      --card-bg: #161b22;
      --card-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
      --card-hover-border: #58a6ff;
      --card-hover-shadow: 0 10px 24px rgba(88, 166, 255, 0.18);
      --footer-text: #8b949e;
    }
  }

  /* Base Styles */
  *, *::before, *::after {
    box-sizing: border-box;
  }

  body {
    background-color: var(--bg-color);
    color: var(--text-color);
    transition: background-color 0.3s ease, color 0.3s ease;
  }

  /* ── NAVIGATION BAR ── */
  .navbar { 
    display: flex; 
    align-items: center; 
    justify-content: flex-end; 
    gap: 20px; 
    padding: 10px 0; 
    font-size: 0.98em; 
    flex-wrap: wrap; 
    margin-bottom: 28px; 
  }
  .navbar a { 
    text-decoration: none; 
    color: var(--link-color); 
    font-weight: 600; 
  }
  .navbar a:hover { text-decoration: underline; }
  .nav-toggle, .nav-toggle-label { display: none; }
  .navbar-links { display: flex; gap: 24px; }
  
  /* Mobile Navigation */
  @media (max-width: 768px) {
    .navbar { justify-content: space-between; margin-bottom: 20px; }
    .nav-toggle-label { 
      display: block; 
      cursor: pointer; 
      padding: 6px 12px; 
      border: 1px solid var(--border-color); 
      border-radius: 6px; 
      margin-left: auto; 
      user-select: none; 
      color: var(--text-color);
      font-size: 0.92rem;
    }
    .navbar-links { 
      display: none; 
      flex-direction: column; 
      width: 100%; 
      margin-top: 10px; 
      padding: 10px 14px;
      border: 1px solid var(--border-color);
      border-radius: 8px;
      background-color: var(--card-bg);
      gap: 12px;
    }
    .nav-toggle:checked + .nav-toggle-label + .navbar-links { display: flex; }
  }

  /* ── HERO & BADGE ROW ── */
  .hero-section {
    text-align: center;
    margin-bottom: 2rem;
  }
  .profile-avatar {
    border-radius: 50%;
    margin-bottom: 14px;
    border: 2px solid var(--border-color);
    object-fit: cover;
  }
  .badge-row {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 8px;
    margin-top: 16px;
  }
  .badge-row a {
    display: inline-flex;
    transition: transform 0.2s ease, opacity 0.2s ease;
  }
  .badge-row a:hover {
    transform: translateY(-2px);
    opacity: 0.9;
  }
  .badge-row img {
    border-radius: 4px;
  }

  /* ── EDITORIAL ACADEMIC BIO (FULL THEME WIDTH + TYPST JUSTIFICATION) ── */
  .bio-section {
    width: 100%;
    margin: 2rem 0 2.5rem 0;
    padding: 1.75rem 0;
    border-top: 1px solid var(--border-color);
    border-bottom: 1px solid var(--border-color);
    scroll-margin-top: 80px;
  }
  .bio-section p {
    font-size: 1.03rem;
    line-height: 1.8;
    color: var(--text-color);
    text-align: justify;
    text-justify: inter-word;
    -webkit-hyphens: auto;
    hyphens: auto;
    text-wrap: pretty;
    margin: 0;
  }

  /* ── INTERACTIVE FLASHCARD GRID (Full Theme Width, Balanced 2-Card Layout) ── */
  .card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 260px), 1fr));
    gap: 1.5rem;
    width: 100%;
    margin: 2.5rem 0;
  }

  .flashcard {
    background: var(--card-bg);
    border: 1px solid var(--border-color);
    border-radius: 10px;
    padding: 1.5rem;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 185px;
    text-decoration: none !important;
    color: var(--text-color) !important;
    box-shadow: var(--card-shadow);
    transition: transform 0.25s cubic-bezier(0.25, 1, 0.5, 1), 
                box-shadow 0.25s cubic-bezier(0.25, 1, 0.5, 1), 
                border-color 0.25s ease,
                background-color 0.25s ease;
  }

  .flashcard:hover {
    transform: translateY(-5px);
    border-color: var(--card-hover-border);
    box-shadow: var(--card-hover-shadow);
  }

  .card-tag {
    align-self: flex-start;
    font-size: 0.68rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    padding: 0.2rem 0.55rem;
    border-radius: 4px;
    margin-bottom: 0.75rem;
  }

  /* Distinct Tags */
  .tag-publications { background-color: rgba(3, 102, 214, 0.12); color: #0366d6; }
  .tag-news { background-color: rgba(40, 167, 69, 0.12); color: #28a745; }

  @media (prefers-color-scheme: dark) {
    .tag-publications { color: #58a6ff; }
    .tag-news { color: #56d364; }
  }

  .flashcard h3 {
    font-size: 1.2rem;
    font-weight: 700;
    margin: 0 0 0.5rem 0 !important;
    color: var(--heading-color);
    border-bottom: none !important;
  }

  .flashcard p {
    font-size: 0.86rem;
    color: var(--subtext-color);
    line-height: 1.55;
    margin: 0;
  }

  .card-cta {
    display: inline-block;
    margin-top: 1.1rem;
    font-size: 0.82rem;
    font-weight: 600;
    color: var(--link-color);
    transition: transform 0.2s ease;
  }

  .flashcard:hover .card-cta {
    transform: translateX(4px);
  }

  .award-pill {
    display: inline-block;
    background-color: #d97706;
    color: #ffffff;
    font-size: 0.65rem;
    font-weight: 700;
    padding: 2px 6px;
    border-radius: 3px;
    text-transform: uppercase;
    margin-bottom: 4px;
  }

  /* ── MOBILE OPTIMIZATIONS (Phones & Narrow Viewports) ── */
  @media (max-width: 768px) {
    .hero-section {
      margin-bottom: 1.5rem;
    }
    .bio-section {
      margin: 1.5rem 0 1.75rem 0;
      padding: 1.25rem 0;
    }
    .bio-section p {
      font-size: 0.96rem;
      line-height: 1.68;

    }
    .card-grid {
      gap: 1rem;
      margin: 1.5rem 0;
    }
    .flashcard {
      padding: 1.25rem;
      min-height: auto;
    }
  }

  /* Clean Theme Overrides */
  h1, h2, h3 { color: var(--heading-color); border-bottom: none !important; }
  hr { display: none !important; }
</style>

<!-- Top Navigation Bar -->
<div class="navbar">
  <input type="checkbox" id="nav-toggle" class="nav-toggle">
  <label for="nav-toggle" class="nav-toggle-label">☰ Menu</label>
  <div class="navbar-links">
    <a href="News/">News</a>
    <a href="publications">Publications</a>
    <a href="cv">CV</a>
  </div>
</div>

<!-- Header / Profile Section -->
<div class="hero-section">
  <img src="images/profile.jpeg" alt="Sheikh Hefzul Bari" width="150" height="150" class="profile-avatar">
  
  <h1 style="font-weight: 700; margin-top: -4px;">Sheikh Hefzul Bari</h1>
  
  <p>
    <strong>Specially Appointed Assistant Professor (Research)</strong>, Tohoku University, Japan<br>
    <em>Suspended sediment dynamics &bull; Climate change &bull; Compound flooding &bull; River continuum</em>
  </p>

  <!-- Social & Credentials Badges -->
<!-- Social & Credentials Badges -->
  <div class="badge-row">
    <a href="https://orcid.org/0000-0003-2635-2146" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=flat&logo=orcid&logoColor=white" alt="ORCID"></a>
    <a href="https://www.researchgate.net/profile/Sheikh-Hefzul-Bari" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/ResearchGate-00CCBB?style=flat&logo=researchgate&logoColor=white" alt="ResearchGate"></a>
    <a href="https://scholar.google.com/citations?user=6c-lCXEAAAAJ&hl=en" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
    <a href="https://www.linkedin.com/in/shbari" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
    <a href="mailto:bari.sheikh.hefzul.d5@tohoku.ac.jp"><img src="https://img.shields.io/badge/Get_in_touch-EA4335?style=flat&logo=gmail&logoColor=white" alt="Get in touch"></a>
    <a href="cv"><img src="https://img.shields.io/badge/CV-6D28D9?style=flat&logo=document&logoColor=white" alt="Curriculum Vitae"></a>
  </div>
</div>

<!-- Bio Section (Minimal Editorial Framing) -->
<section id="about" class="bio-section" lang="en">
  <p>
    I study hydrology and fluvial&ndash;coastal systems in a changing climate, focusing on how hydrological and geomorphological processes shape suspended sediment dynamics from mountain headwaters to river mouths. My research also explores extreme events, with the aim of developing data-driven hazard assessment tools and resilience-oriented adaptation strategies. To achieve this, I use observational and large-ensemble climate simulation data. I am currently working as a <strong>Specially Appointed Assistant Professor at Tohoku University</strong>.
  </p>
</section>

<!-- Directory / Interactive Flashcards Grid (2 Equal-Width Cards) -->
<main class="card-grid">
  <!-- Publications Card -->
  <a href="publications" class="flashcard">
    <div>
      <div class="card-tag tag-publications">Latest Publication</div>
      <h3>Publications</h3>
      <p id="latest-pub-text">
        Ugajin R, Yokoo Y, Sayama T, Bari, SH. and Leong C. (2026). Improving Rainfall-Runoff-Inundation Model for realistic representations of main river with levees. <em>Hydrological Research Letters</em>, 20(2), pp.127&ndash;134.
      </p>
    </div>
    <span class="card-cta">View all publications &rarr;</span>
  </a>

  <!-- News Card -->
  <a href="News/" class="flashcard">
    <div>
      <div class="card-tag tag-news">Latest Update</div>
      <h3>News</h3>
      <p>
        <span class="award-pill">🏆 Honored</span><br>
        Received the <strong>Japan Society of Hydrology and Water Resources (JSHWR) Award</strong>.
      </p>
    </div>
    <span class="card-cta">Read all news &rarr;</span>
  </a>
</main>

<!-- Footer -->
<div style="text-align: center; margin-top: 44px; font-size: 0.88em; color: var(--footer-text);">
  <p style="margin-bottom: 6px;">
    &copy; 2026 Sheikh Hefzul Bari. All rights reserved.
  </p>
  <p style="margin: 0;">
    <small>Last updated: 5 December 2026</small>
  </p>
</div>

<!-- Auto-sync Latest Publication from publications.md -->
<script>
  fetch('publications')
    .then(response => response.text())
    .then(html => {
      const parser = new DOMParser();
      const doc = parser.parseFromString(html, 'text/html');
      const firstLi = doc.querySelector('ol li');
      if (firstLi) {
        const clone = firstLi.cloneNode(true);
        clone.querySelectorAll('a').forEach(a => a.remove());
        const citation = clone.textContent.trim().replace(/\s+/g, ' ');
        if (citation.length > 20) {
          document.getElementById('latest-pub-text').textContent = citation;
        }
      }
    })
    .catch(() => {});
</script>
