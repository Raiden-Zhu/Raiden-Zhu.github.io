---
layout: research-home
title: About
permalink: /
---
<main id="main">
  <section class="hero" aria-labelledby="name">
    <div class="hero-copy">
      <h1 id="name">Tongtian Zhu</h1>
      <p class="hero-bio">I am a Ph.D. candidate at the Computer Science Department of <a href="https://www.zju.edu.cn/english/">Zhejiang University (ZJU)</a>, advised by Professors <a href="https://person.zju.edu.cn/en/wangcan">Can Wang</a> and <a href="https://person.zju.edu.cn/en/0082004">Chun Chen</a>.</p>
      <p class="hero-bio">I study how data, architectures, and optimizers jointly shape learning dynamics and generalization. My current research focuses on <strong>large-scale language model pretraining</strong>, particularly the co-design of data mixtures and training architectures.</p>
      <div class="hero-links" aria-label="Contact and profiles">
        <a href="mailto:raiden@zju.edu.cn"><img src="/assets/img/home-reference/email.png" alt="" width="19" height="19">Email</a>
        <a href="https://scholar.google.com/citations?user=QvBDUsIAAAAJ&amp;hl=en"><img src="/assets/img/home-reference/scholar.png" alt="" width="19" height="19">Google Scholar</a>
        <a href="https://github.com/Raiden-Zhu"><img src="/assets/img/home-reference/github.png" alt="" width="19" height="19">GitHub</a>
        <a href="https://x.com/Tongtian_Zhu"><img src="/assets/img/home-reference/x.png" alt="" width="19" height="19">X</a>
      </div>
    </div>
    <figure class="portrait">
      <img src="/assets/img/photo_10.jpg" alt="Tongtian Zhu at West Lake in Hangzhou" width="262" height="278" fetchpriority="high">
      <figcaption>West Lake, Hangzhou</figcaption>
    </figure>
  </section>
  <section class="research-areas" aria-label="Research interests">
    <div class="area"><p class="eyebrow">Research area</p><h2>New training paradigms</h2><p>Exploring new ways to train language models (and beyond), rethinking how learning signals are generated and parameters are updated. <em class="work-note">New work coming soon!</em></p></div>
    <div class="area"><p class="eyebrow">Research area</p><h2>Decentralized learning</h2><p>Understanding learning in distributed systems, including <a href="https://arxiv.org/abs/2306.02913">training dynamics</a>, <a href="https://arxiv.org/abs/2206.12680">generalization</a>, <a href="https://openreview.net/forum?id=2TIYkqieKw">data influence</a>, and <a href="https://openreview.net/forum?id=lWGMbJRCtQ">communication scheduling</a>.</p></div>
    <div class="area"><p class="eyebrow">Research area</p><h2>Science of learning</h2><p>Studying learning mechanisms, such as <a href="https://arxiv.org/abs/2306.02913">training dynamics / implicit bias</a>, <a href="https://arxiv.org/abs/2406.09189">symmetries</a>, and <a href="https://openreview.net/forum?id=lWGMbJRCtQ">emergence of mergeability</a>.</p></div>
  </section>
  <section class="research" id="research" aria-labelledby="research-heading">
    <div class="section-heading"><div><p class="eyebrow">Publications</p><h2 id="research-heading">Selected research</h2></div><a href="/publications/">All publications →</a></div>
    <p class="research-motto">My research is my brand; papers are my products.</p>
    <nav class="research-map" aria-labelledby="research-map-title">
      <p id="research-map-title">Decentralized learning</p>
      <a href="#single-merging">
        <svg viewBox="0 0 72 26" width="72" height="26" aria-hidden="true">
          <path d="M3 13H23M13 4V22" opacity=".55"/>
          <path d="M3 13 13 4 23 13 13 22Z"/>
          <g fill="#ded1e7">
            <circle cx="3" cy="13" r="2.35"/><circle cx="13" cy="4" r="2.35"/>
            <circle cx="23" cy="13" r="2.35"/><circle cx="13" cy="22" r="2.35"/>
          </g>
          <path d="M30 13H42M37.5 9.7 42 13 37.5 16.3"/>
          <g opacity=".76">
            <path d="M49 13 59 4 69 13 59 22Z"/>
            <g fill="var(--paper)">
              <circle cx="49" cy="13" r="2.35"/><circle cx="59" cy="4" r="2.35"/>
              <circle cx="69" cy="13" r="2.35"/><circle cx="59" cy="22" r="2.35"/>
            </g>
          </g>
        </svg>
        <span>Communication <span>scheduling</span></span>
      </a>
      <a href="#dice">
        <svg viewBox="0 0 80 26" width="80" height="26" aria-hidden="true">
          <defs>
            <marker id="influence-arrow" markerWidth="5" markerHeight="5" refX="5" refY="2.5" orient="auto" markerUnits="userSpaceOnUse">
              <path d="M0 0 5 2.5 0 5 1.2 2.5Z" fill="currentColor" stroke="none"/>
            </marker>
          </defs>
          <rect x="2" y="10" width="17" height="6" fill="#d8c7e3" stroke="none"/>
          <rect x="2" y="4" width="17" height="18" rx="1.2"/>
          <path d="M2 10H19M2 16H19M8 4V22" stroke-width="1" opacity=".75"/>
          <g marker-end="url(#influence-arrow)">
            <path d="M19 13H30"/>
            <path d="M35 13 51 7.5" opacity=".85"/><path d="M35 13 51 18.5" opacity=".85"/>
            <g opacity=".58">
              <path d="M54 6.5 73.5 3.5"/><path d="M54 6.5 73.5 12.3"/><path d="M54 19.5 73.5 22.5"/>
            </g>
          </g>
          <circle cx="34.5" cy="13" r="3.5" fill="currentColor"/>
          <g fill="#ded1e7">
            <circle cx="54" cy="6.5" r="2.55"/><circle cx="54" cy="19.5" r="2.55"/>
          </g>
          <g fill="var(--paper)" opacity=".7">
            <circle cx="76" cy="3" r="1.8"/><circle cx="76" cy="13" r="1.8"/><circle cx="76" cy="23" r="1.8"/>
          </g>
        </svg>
        <span>Data influence <span>propagation</span></span>
      </a>
      <a href="#dsgd-sam">
        <svg viewBox="0 0 72 26" width="72" height="26" aria-hidden="true">
          <g transform="translate(48 13) rotate(-13)">
            <ellipse rx="21" ry="9.6" opacity=".4"/>
            <ellipse rx="14.5" ry="6.5" opacity=".58"/>
            <ellipse rx="7.5" ry="3.5" opacity=".76"/>
          </g>
          <path d="M4 4C15 4 21 9 26 14S37 21 48 13" stroke-width="2"/>
          <g fill="var(--paper)">
            <circle cx="4" cy="4" r="2.4"/><circle cx="26" cy="14" r="2.1"/>
          </g>
          <circle cx="48" cy="13" r="2.35" fill="currentColor"/>
        </svg>
        <span>Training <span>dynamics</span></span>
      </a>
    </nav>
    <article class="paper" id="single-merging">
      <a class="paper-visual" href="https://openreview.net/forum?id=lWGMbJRCtQ" aria-label="Read the single global merging paper"><span class="venue-badge venue-badge--split"><span class="venue-conference">ICLR 2026</span><span class="venue-honor"><strong>Oral</strong> · Top 1.2%</span></span><img src="/assets/img/publication_preview/single-merge-hd.webp" alt="Concept illustration: local training with sparse gossip followed by one final parameter average" width="1672" height="940" loading="lazy"></a>
      <div class="paper-body">
        <p class="paper-kicker"><span class="paper-index">01</span><span>ICLR 2026</span><span class="honor">Oral</span></p>
        <h3><a href="https://openreview.net/forum?id=lWGMbJRCtQ">On the Surprising Effectiveness of a Single Global Merging in Decentralized Learning</a></h3>
        <p class="takeaway">A single global model merging can be remarkably effective in decentralized learning, challenging conventional wisdom about frequent communication.</p>
        <p class="authors"><strong>Tongtian Zhu</strong><sup>*</sup>, Tianyu Zhang<sup>*</sup>, Mingze Wang, Zhanpeng Zhou, and Can Wang<br><span>* Equal contribution</span></p>
        <div class="paper-links"><a href="https://openreview.net/forum?id=lWGMbJRCtQ">Paper</a><a href="https://github.com/Raiden-Zhu/ICLR-2026-Grokking-in-Decentralized-Learning">Code</a><a href="https://paper-list.notion.site/ICLR-26-The-Grokking-Moment-in-Decentralized-Learning-On-The-Surprising-Effectiveness-of-A-Singl-2f43218102c0805d99d6e56d2934fac4?source=copy_link">Blog</a></div>
      </div>
    </article>
    <article class="paper" id="dice">
      <a class="paper-visual dice" href="https://openreview.net/forum?id=2TIYkqieKw" aria-label="Read the DICE paper"><span class="venue-badge">ICLR 2025</span><img src="/assets/img/publication_preview/dice-hd.webp" alt="Concept illustration: data influence cascading across a decentralized network" width="1672" height="941" loading="lazy"></a>
      <div class="paper-body">
        <p class="paper-kicker"><span class="paper-index">02</span><span>ICLR 2025</span></p>
        <h3><a href="https://openreview.net/forum?id=2TIYkqieKw">DICE: Data Influence Cascade in Decentralized Learning</a></h3>
        <p class="takeaway">We study how data influence propagates in decentralized learning and reveal a cascade effect that shapes training dynamics.</p>
        <p class="authors"><strong>Tongtian Zhu</strong>, Wenhao Li, Can Wang, and Fengxiang He</p>
        <div class="paper-links"><a href="https://openreview.net/forum?id=2TIYkqieKw">Paper</a><a href="https://github.com/Raiden-Zhu/ICLR-2025-DICE">Code</a><a href="/blog/2025/DICE/">Project</a></div>
      </div>
    </article>
    <article class="paper" id="dsgd-sam">
      <button class="paper-visual original-figure" type="button" data-figure-open aria-haspopup="dialog" aria-controls="dsgd-figure-dialog" aria-label="Enlarge the original DSGD and SAM figure"><span class="venue-badge">ICML 2023</span><img src="/assets/img/publication_preview/dsgd-sam-pastel.webp" alt="Concept illustration: decentralized SGD linked asymptotically to average-direction SAM" width="1672" height="941" loading="lazy"></button>
      <div class="paper-body">
        <p class="paper-kicker"><span class="paper-index">03</span><span>ICML 2023</span></p>
        <h3><a href="https://arxiv.org/abs/2306.02913">Decentralized SGD and Average-direction SAM are Asymptotically Equivalent</a></h3>
        <p class="takeaway">We prove that decentralized SGD and average-direction SAM are asymptotically equivalent, providing a unified understanding of their implicit regularization.</p>
        <p class="authors"><strong>Tongtian Zhu</strong>, Fengxiang He, Kaixuan Chen, Mingli Song, and Dacheng Tao</p>
        <div class="paper-links"><a href="https://arxiv.org/abs/2306.02913">Paper</a><a href="https://github.com/Raiden-Zhu/ICML-2023-DSGD-and-SAM">Code</a></div>
      </div>
    </article>
  </section>
  <div class="lower-grid">
    <section class="updates" aria-labelledby="updates-heading">
      <h2 id="updates-heading" class="eyebrow">Recent updates</h2>
      <ol>
        <li><time datetime="2026-01-26">Jan 26, 2026</time><p>Our paper <a href="#single-merging">“On the Surprising Effectiveness of a Single Global Merging in Decentralized Learning”</a> has been accepted to ICLR 2026 <span class="news-honor">(Oral Presentation, Top 1.2%)</span>.</p></li>
        <li><time datetime="2025-08-09">Aug 09, 2025</time><p>Gave a talk at the <a href="https://c2sml.cn/conference_en.html">Conference on Scientific Machine Learning (CSML 2025)</a>.</p></li>
        <li><time datetime="2025-01-23">Jan 23, 2025</time><p>Our <a href="#dice">DICE paper</a> was accepted to <a href="https://openreview.net/forum?id=2TIYkqieKw">ICLR 2025</a>.</p></li>
      </ol>
    </section>
    <section class="beyond" aria-labelledby="beyond-heading">
      <h2 id="beyond-heading" class="eyebrow">Beyond research</h2>
      <p>Outside of research, I enjoy drawing and basketball. They help me stay curious and balanced.</p>
      <img class="westlake-sketch" src="/assets/img/home-reference/westlake-sketch-v3.png" width="350" height="140" alt="West Lake line illustration with the note: Good ideas in a better tomorrow." loading="lazy">
    </section>
  </div>
  <section class="visitor-map-section" aria-labelledby="visitor-map-heading">
    <div class="visitor-map-heading"><h2 id="visitor-map-heading" class="eyebrow">Visitors around the world</h2><a href="https://raiden-zhu.goatcounter.com/" target="_blank" rel="noopener noreferrer">Visit statistics ↗</a></div>
    <div class="visitor-map-widget">
      <script type="text/javascript" id="mmvst_globe" src="https://mapmyvisitors.com/globe.js?d=h_OPw58FFc382kx2VEmCdwaGd1V8_mWrFG7IT5Jyq84&amp;cl=78618e&amp;co=f1edf3&amp;w=60"></script>
      <noscript><a href="https://mapmyvisitors.com/web/1c8io"><img src="https://mapmyvisitors.com/map.png?d=h_OPw58FFc382kx2VEmCdwaGd1V8_mWrFG7IT5Jyq84&amp;cl=ffffff" alt="Visitor locations on a world map"></a></noscript>
    </div>
  </section>
</main>
<dialog id="dsgd-figure-dialog" class="figure-dialog" aria-labelledby="figure-dialog-title">
  <div class="figure-dialog-header"><div><p class="eyebrow">ICML 2023 · Research figure</p><h2 id="figure-dialog-title">Decentralized SGD &amp; sharpness-aware minimization</h2></div><button type="button" data-figure-close aria-label="Close enlarged figure">Close</button></div>
  <img src="/assets/img/publication_preview/230705%20DSGD_SAM%20(2).png" alt="Original unmodified research figure showing decentralized training and SAM optimization geometry" width="1672" height="941">
  <p class="figure-dialog-caption">Original research figure · <a href="https://arxiv.org/abs/2306.02913">Read the paper</a></p>
</dialog>
