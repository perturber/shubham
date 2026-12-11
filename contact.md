---
title: Contact
permalink: /contact/
---

<div class="page-head">
  <div class="page-head-left">
    <h1>Contact</h1>
    <span class="ph-sub">Email is the best way to reach me</span>
  </div>
</div>

<div class="contact-grid">
  <div>
    <div>
      <span class="eyebrow">Email</span>
      <div class="contact-email-row">
        <a href="mailto:{{ site.email }}" class="contact-email-link">{{ site.email }}</a>
        <button id="copy-email-btn" type="button" class="copy-btn">Copy</button>
      </div>
    </div>

    <div class="contact-office">
      <span class="eyebrow">Office</span>
      <p>
        Room 1.66<br>
        Max Planck Institute for Gravitational Physics (Albert Einstein Institute)<br>
        Astrophysical and Cosmological Relativity Group<br>
        Am Mühlenberg 1, 14476 Potsdam, Germany
      </p>
    </div>
  </div>

  <div>
    <span class="eyebrow">Profiles</span>
    <div style="border-top:1px solid var(--rule);margin-top:12px;">
      <a href="https://www.aei.mpg.de/person/173463/25873" class="profile-row"><span>AEI Profile</span><span>aei.mpg.de ↗</span></a>
      <a href="https://github.com/perturber" class="profile-row"><span>GitHub</span><span>github.com/perturber ↗</span></a>
      <a href="https://inspirehep.net/authors/2739234" class="profile-row"><span>INSPIRE-HEP</span><span>2739234 ↗</span></a>
      <a href="https://orcid.org/0009-0004-5838-1886" class="profile-row"><span>ORCID</span><span class="tnum">0009-0004-5838-1886 ↗</span></a>
      <a href="https://www.linkedin.com/in/shubham-kejriwal-919976192/" class="profile-row"><span>LinkedIn</span><span>Profile ↗</span></a>
      <a href="https://www.youtube.com/@ShubhamKejriwal" class="profile-row"><span>YouTube</span><span>@ShubhamKejriwal ↗</span></a>
    </div>
  </div>
</div>

<script>
(function () {
  var btn = document.getElementById("copy-email-btn");
  if (!btn) return;
  btn.addEventListener("click", function () {
    if (navigator.clipboard) {
      navigator.clipboard.writeText("{{ site.email }}");
      btn.textContent = "Copied";
      setTimeout(function () { btn.textContent = "Copy"; }, 1400);
    }
  });
})();
</script>
