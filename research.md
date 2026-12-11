---
title: Research
permalink: /research/
mathjax: true
---

<div class="page-head">
  <div class="page-head-left">
    <h1>Research</h1>
    <span class="ph-sub">Gravitational-wave data analysis across current &amp; future detectors</span>
  </div>
  <a href="{{ site.baseurl }}/publications/" class="section-more">See all papers <span>→</span></a>
</div>

<nav class="jump-bar" aria-label="On this page">
  <a href="#res-intro">Overview &amp; GWSky</a>
  <a href="#res-bias">Systematic Biases &amp; SPLIT</a>
  <a href="#res-qpe">Multimessenger EMRIs &amp; QPEs</a>
  <a href="#res-code">Waveforms &amp; Open Software</a>
</nav>

<div class="essay-col">

  <section id="res-intro" class="essay-section">
    <p>My research develops statistical and machine-learning inference methods for current and future gravitational-wave observatories — from ground-based networks to the space-based <a href="https://www.lisamission.org/" class="obs-link">Laser Interferometer Space Antenna (LISA)</a> — as part of the ERC project <a href="https://gwsky.org" class="obs-link">GWSky</a> at the Albert Einstein Institute in Potsdam.</p>

    <p>A major focus of my work is <strong>extreme-mass-ratio inspirals (EMRIs)</strong>, where a stellar-mass compact object spirals into a massive black hole (<a href="https://arxiv.org/abs/2402.07571" class="obs-link-brass">LISA Definition Study Report</a>). EMRI signals remain in the LISA band for months to years and complete \(\sim 10^5\) orbital cycles, letting us map the spacetime around massive black holes and test General Relativity with extraordinary precision.</p>

    <figure class="plate-block">
      <div class="plate-head">
        <span>Media 01 · Equatorial Kerr orbits — EMRI vs. IMRI</span>
        <a href="https://github.com/bleather/FEWview" class="obs-link-brass">FEWView ↗</a>
      </div>
      <div class="video-container">
        <video controls playsinline muted loop preload="metadata" poster="{{ site.baseurl }}/assets/media/emri_imri_orbits_poster.png">
          <source src="{{ site.baseurl }}/assets/media/emri_imri_orbits.mp4" type="video/mp4">
        </video>
      </div>
      <figcaption class="plate-caption">Side-by-side equatorial Kerr inspirals around a spinning massive black hole (\(M = 10^6\,M_\odot\), \(a = 0.9\)), contrasting an <strong>EMRI</strong> (\(\mu = 10\,M_\odot\), \(\sim 4.1 \times 10^4\) orbits over \(1.2\;\mathrm{yr}\), left) with an <strong>IMRI</strong> (\(\mu = 10^4\,M_\odot\), \(\sim 40\) orbits over \(10.5\;\mathrm{hr}\), right). Visualized with <a href="https://github.com/bleather/FEWview" class="obs-link-brass">FEWView</a> and <a href="https://github.com/BlackHolePerturbationToolkit/FastEMRIWaveforms" class="obs-link-brass">FastEMRIWaveforms</a>.</figcaption>
    </figure>
  </section>

  <section id="res-bias" class="essay-section">
    <h2>Systematic Biases &amp; Robust Inference</h2>

    <figure class="plate-block">
      <div class="plate-head"><span>Fig. 1 · Bias-Corrected Importance Sampling</span><a href="https://arxiv.org/abs/2503.01120" class="obs-link-brass">Link ↗</a></div>
      <img class="plate-bias" src="{{ site.baseurl }}/assets/graded/bias-desktop.png" width="1200" height="600" alt="Waveform manifold projection and bias-corrected importance sampling ladder" loading="lazy">
      <figcaption class="plate-caption">Left: a vacuum-GR fit lands biased on \(\varphi_0\) away from the true signal \(h(\psi_s, \varphi_s)\). Right: importance sampling along shifted manifolds \(\varphi_0 \to \varphi_4\) recovers unbiased beyond-GR and environmental parameters cheaply (<a href="https://arxiv.org/abs/2503.01120" class="obs-link-brass">Kejriwal et al. 2025</a>).</figcaption>
    </figure>

    <p>The extreme phase sensitivity of long gravitational-wave inspirals is both an opportunity and a challenge. Leaving subtle “beyond-vacuum-GR” perturbations — such as torques from an accretion disk or deviations from General Relativity — out of the analysis can badly bias the inferred source parameters, while modeling several effects simultaneously introduces strong correlations between them (<a href="https://arxiv.org/abs/2312.13028" class="obs-link-brass">Kejriwal et al. 2024</a>).</p>

    <p>A large part of my work is developing inference methods that measure these effects reliably and cheaply, for single sources and across populations (<a href="https://arxiv.org/abs/2510.17398" class="obs-link-brass">Kejriwal et al. 2025</a>), and that remain robust when waveform models or detector data are imperfect — including loosely-coherent segmented inference (<a href="https://arxiv.org/abs/2606.13728" class="obs-link-brass">SPLIT, Kejriwal 2026</a>).</p>
  </section>

  <section id="res-qpe" class="essay-section">
    <h2>Multimessenger EMRIs &amp; Quasi-Periodic Eruptions</h2>

    <figure class="plate-block">
      <div class="plate-head"><span>Fig. 2 · Disk-piercing EMRI &amp; eRO-QPE2 light curve</span><a href="https://arxiv.org/abs/2404.00941" class="obs-link-brass">Link ↗</a></div>
      <div class="plate-diptych-top">
        <img class="plate-em" src="{{ site.baseurl }}/assets/graded/em-dark.png" width="680" height="544" alt="Schematic of an EMRI piercing an accretion disk" loading="lazy">
        <p class="plate-caption" style="margin-top:0;">An inclined EMRI evolving inside a matter-rich accretion disk (from <a href="https://arxiv.org/abs/2404.00941" class="obs-link-brass">Kejriwal et al. 2024</a>, courtesy of Vojtěch Witzany). Repeated disk crossings can drive hour-scale soft X-ray flares like those observed in eRO-QPE2 below (August 2020 XMM-Newton observation, from <a href="https://arxiv.org/abs/2411.00289" class="obs-link-brass">Pasham, Kejriwal et al. 2024</a>, courtesy of Dheeraj R. Pasham).</p>
      </div>
      <img class="plate-qpe" src="{{ site.baseurl }}/assets/graded/qpe-dark.png" width="1200" height="474" alt="X-ray light curve of eRO-QPE2" loading="lazy">
    </figure>

    <p>Quasi-periodic eruptions (QPEs) are repeating soft X-ray flares with periods of hours (\(\sim 10^{-4}\) Hz) that are emerging as possible electromagnetic counterparts of EMRIs embedded in accretion disks; see e.g. <a href="https://arxiv.org/abs/2303.16231" class="obs-link-brass">Linial &amp; Metzger (2023)</a>. We studied the prospect of observing the same EMRI in X-rays and in gravitational waves (<a href="https://arxiv.org/abs/2404.00941" class="obs-link-brass">Kejriwal et al. 2024</a>), and analyzed the quasi-periodic oscillation source RE J1034+396, which may host an orbiting compact object of \(\approx 47\,M_\odot\) with a \(\approx 25\%\) chance of detection by LISA.</p>

    <p>QPE flare timings can also directly constrain the parameters of the EMRI and of the massive black hole (<a href="https://iopscience.iop.org/article/10.3847/1538-4357/ae003b" class="obs-link-brass">Chakraborty et al. 2025</a>).</p>
  </section>

  <section id="res-code" class="essay-section">
    <h2>Waveforms &amp; Open Software</h2>

    <figure class="plate-block">
      <div class="plate-head"><span>Fig. 3 · StableEMRIFisher (4×4 sub-corner · click to view full 14D plot)</span><a href="https://github.com/perturber/StableEMRIFisher" class="obs-link-brass">GitHub ↗</a></div>
      <img id="sef-preview" class="plate-zoomable plate-sef" src="{{ site.baseurl }}/assets/graded/sef-crop-dark.png" width="720" height="706" alt="4x4 MCMC vs Fisher Matrix posterior corner plot" loading="lazy">
      <figcaption class="plate-caption" style="text-align:center;">
        <span class="swatch" style="border-color:var(--steel)"></span>MCMC
        <span class="swatch" style="border-color:var(--copper);margin-left:10px"></span>Fisher · Fast GPU parameter-estimation forecasts built on <em>FastEMRIWaveforms</em>.
      </figcaption>
    </figure>

    <p>High-precision EMRI parameter estimation and population forecasting depend on fast, numerically reliable waveform derivatives across a 14-dimensional parameter space. I am a core developer of <a href="https://github.com/perturber/StableEMRIFisher" class="obs-link">StableEMRIFisher</a>, a GPU-accelerated Python package for computing stable waveform derivatives and Fisher information matrices that closely track full MCMC posteriors at a fraction of the computational cost.</p>

    <p>I also contribute to <a href="https://github.com/BlackHolePerturbationToolkit/FastEMRIWaveforms" class="obs-link">FastEMRIWaveforms</a> within the Black Hole Perturbation Toolkit and work on open data-analysis infrastructure as a core member of the LISA Consortium and full member of the LISA Distributed Data Processing Centre.</p>
  </section>

</div>

<div class="lightbox" id="sef-lightbox" role="dialog" aria-modal="true" aria-label="Full 14D StableEMRIFisher corner plot">
  <button type="button" class="lb-btn lb-close" id="sef-close" aria-label="Close">✕</button>
  <figure class="lightbox-figure">
    <img class="lightbox-sef-img" src="{{ site.baseurl }}/assets/SEF.png" alt="Full 14-parameter MCMC vs Fisher Matrix corner plot">
    <figcaption>Full 14-parameter EMRI Fisher Matrix vs. MCMC comparison from StableEMRIFisher.</figcaption>
  </figure>
</div>

<script>
(function () {
  var trigger = document.getElementById("sef-preview");
  var box = document.getElementById("sef-lightbox");
  var closeBtn = document.getElementById("sef-close");
  if (!trigger || !box) return;
  function close() { box.classList.remove("open"); document.body.classList.remove("lightbox-open"); }
  trigger.addEventListener("click", function () { box.classList.add("open"); document.body.classList.add("lightbox-open"); });
  if (closeBtn) closeBtn.addEventListener("click", close);
  box.addEventListener("click", function (e) { if (e.target === box) close(); });
  document.addEventListener("keydown", function (e) { if (e.key === "Escape" && box.classList.contains("open")) close(); });
})();
</script>
