---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<style>
  /* All rules are scoped to .cv-* classes so nothing else on the site is affected. */
  .cv-accent { --cv-accent: #2f7f93; }
  .cv-heading {
    display: flex; align-items: center; gap: 0.6em;
    margin: 2.2em 0 1em; padding-bottom: 0.35em;
    border-bottom: 2px solid rgba(47, 127, 147, 0.35);
    font-size: 1.35em;
  }
  .cv-heading i {
    display: inline-flex; align-items: center; justify-content: center;
    width: 1.9em; height: 1.9em; border-radius: 50%;
    background: rgba(47, 127, 147, 0.12); color: #2f7f93; font-size: 0.75em;
  }
  .cv-timeline { position: relative; margin: 0 0 1em 0.6em; padding-left: 1.6em; border-left: 2px solid rgba(47, 127, 147, 0.25); }
  .cv-item { position: relative; margin-bottom: 1.6em; }
  .cv-item:last-child { margin-bottom: 0.4em; }
  .cv-item::before {
    content: ""; position: absolute; left: -2.15em; top: 0.35em;
    width: 0.85em; height: 0.85em; border-radius: 50%;
    background: #2f7f93; box-shadow: 0 0 0 4px rgba(47, 127, 147, 0.18);
  }
  .cv-item-head { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: baseline; gap: 0.3em 1em; }
  .cv-item-title { font-weight: 700; font-size: 1.02em; }
  .cv-date {
    font-size: 0.78em; font-weight: 600; letter-spacing: 0.02em; white-space: nowrap;
    padding: 0.15em 0.65em; border-radius: 999px;
    background: rgba(47, 127, 147, 0.12); color: #2f7f93;
  }
  .cv-org { font-size: 0.92em; opacity: 0.8; margin: 0.15em 0 0.4em; }
  .cv-org i { margin-right: 0.35em; }
  .cv-details { margin: 0.3em 0 0 0; padding-left: 1.1em; font-size: 0.92em; }
  .cv-details li { margin-bottom: 0.2em; }
  .cv-badge {
    display: inline-block; font-size: 0.75em; font-weight: 700;
    padding: 0.1em 0.6em; margin-left: 0.3em; border-radius: 4px;
    background: rgba(212, 160, 23, 0.18); color: #a77b00; vertical-align: middle;
  }
  .cv-chips { display: flex; flex-wrap: wrap; gap: 0.5em; margin: 0 0 1em; padding: 0; list-style: none; }
  .cv-chips li {
    margin: 0; padding: 0.3em 0.85em; border-radius: 999px; font-size: 0.88em;
    border: 1px solid rgba(47, 127, 147, 0.35); background: rgba(47, 127, 147, 0.06);
  }
  .cv-list { padding-left: 1.2em; }
  .cv-list li { margin-bottom: 0.5em; }
</style>

<h2 class="cv-heading" id="education"><i class="fas fa-graduation-cap" aria-hidden="true"></i>Education</h2>

<div class="cv-timeline">
  <div class="cv-item">
    <div class="cv-item-head">
      <span class="cv-item-title">M.S. in Mathematical Engineering <span class="cv-badge">Summa Cum Laude</span></span>
      <span class="cv-date">2023 – 2025</span>
    </div>
    <div class="cv-org"><i class="fas fa-university" aria-hidden="true"></i>KU Leuven</div>
    <ul class="cv-details">
      <li><i class="fas fa-trophy" aria-hidden="true"></i> Best Student of the Dutch-language version of the Master's Programme</li>
      <li><i class="fas fa-plane" aria-hidden="true"></i> Erasmus exchange at Chalmers University of Technology, Sweden (Fall 2023)</li>
    </ul>
  </div>
  <div class="cv-item">
    <div class="cv-item-head">
      <span class="cv-item-title">B.S. in Engineering Science <span class="cv-badge">Cum Laude</span></span>
      <span class="cv-date">2020 – 2023</span>
    </div>
    <div class="cv-org"><i class="fas fa-university" aria-hidden="true"></i>KU Leuven</div>
  </div>
</div>

<h2 class="cv-heading" id="work-experience"><i class="fas fa-briefcase" aria-hidden="true"></i>Work experience</h2>

<div class="cv-timeline">
  <div class="cv-item">
    <div class="cv-item-head">
      <span class="cv-item-title">PhD Student</span>
      <span class="cv-date">Fall 2025 – present</span>
    </div>
    <div class="cv-org"><i class="fas fa-university" aria-hidden="true"></i>KU Leuven</div>
    <ul class="cv-details">
      <li>Research and teaching</li>
      <li>Supervisor: Wim Michiels</li>
    </ul>
  </div>
  <div class="cv-item">
    <div class="cv-item-head">
      <span class="cv-item-title">Writing Contributor</span>
      <span class="cv-date">Summer 2024 – present</span>
    </div>
    <div class="cv-org"><i class="fas fa-pen-nib" aria-hidden="true"></i>Study Centre of Automatic Information Processing (SAI)</div>
    <ul class="cv-details">
      <li>Covering recent developments in the tech and data science sector</li>
    </ul>
  </div>
</div>

<h2 class="cv-heading" id="programming-languages"><i class="fas fa-code" aria-hidden="true"></i>Programming Languages</h2>

<ul class="cv-chips">
  <li>MATLAB</li>
  <li>Python</li>
  <li>Julia</li>
  <li>R</li>
  <li>C</li>
  <li>C++</li>
  <li>Java</li>
  <li>Magma</li>
</ul>

<h2 class="cv-heading" id="languages"><i class="fas fa-language" aria-hidden="true"></i>Languages</h2>

<ul class="cv-chips">
  <li>Dutch</li>
  <li>English</li>
  <li>French</li>
  <li>Swedish</li>
  <li>German</li>
</ul>

<h2 class="cv-heading" id="publications"><i class="fas fa-book" aria-hidden="true"></i>Publications</h2>

  <ul class="cv-list">{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

<h2 class="cv-heading" id="talks"><i class="fas fa-chalkboard-teacher" aria-hidden="true"></i>Talks</h2>

  <ul class="cv-list">{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

<h2 class="cv-heading" id="teaching"><i class="fas fa-user-graduate" aria-hidden="true"></i>Teaching</h2>

  <ul class="cv-list">{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
