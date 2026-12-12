---
layout: splash
title: "Yifan Zhou | Exoplanets, Planet Formation, and Atmospheres"
permalink: /
excerpt: "How planets form and how their atmospheres change."
description: "Yifan Zhou is an astronomer at the University of Virginia studying how planets form and how their atmospheres change."
author_profile: false
sitemap: true
featured:
  - url: /deep-dive/beta-pic-b-rotation/
    headline: A nine-hour day on β Pictoris b
    finding: We measured how fast this giant planet spins by tracking its brightness in two infrared bands with JWST.
  - url: /deep-dive/ztf0038-day-and-night/
    headline: How heat moves on ZTF0038B
    finding: JWST spectra show that little heat travels from the day side to the night side. An asymmetry in carbon dioxide absorption remains unexplained.
  - url: /deep-dive/pds70c-variable-accretion/
    headline: A growing planet brightens
    finding: Hubble saw stronger hydrogen-alpha emission from PDS 70 c in 2024 than in 2020, suggesting a change in how fast the planet was gathering gas.
---

{% include base_path %}

<section class="home-hero" aria-labelledby="home-hero-title">
  <div class="home-hero__inner">
    <div class="home-hero__copy">
      <div class="home-identity">
        <div class="home-portrait">
          <img src="{{ base_path }}/images/{{ site.author.avatar }}" width="1024" height="768" alt="Yifan Zhou">
        </div>
        <div>
          <h1 id="home-hero-title">{{ site.name }}</h1>
          <p>Assistant Professor of Astronomy<br>University of Virginia</p>
        </div>
      </div>
      <p class="home-hero__lead">I study how planets form and how their atmospheres change. My group uses Hubble, JWST, and ground-based telescopes to watch planets grow, measure how fast they spin, and track their weather.</p>
      {% include profile-links.html %}
      <div class="button-row">
        <a class="site-button" href="#discoveries">Featured discoveries</a>
        <a class="site-button site-button--light" href="{{ base_path }}/group/#prospective-students">Prospective students</a>
      </div>
    </div>
    <picture class="home-hero__media">
      <source type="image/webp" srcset="{{ base_path }}/images/home-hero-768.webp 768w, {{ base_path }}/images/home-hero-1536.webp 1536w" sizes="(max-width: 900px) 100vw, (max-width: 1440px) 52vw, 749px">
      <img src="{{ base_path }}/images/home-hero.png" width="1536" height="1024" fetchpriority="high" alt="Artist’s illustration of a forming planet, a brown dwarf heated by a white dwarf, and a space telescope tracking a planet’s brightness.">
    </picture>
  </div>
</section>

<div class="home-page">
  <section class="site-content" aria-labelledby="discoveries">
    <div class="section-heading">
      <h2 id="discoveries">Featured discoveries</h2>
      <a class="card-link" href="{{ base_path }}/deep-dive/">All Deep Dive articles</a>
    </div>
    <div class="research-grid">
      {% for feature in page.featured %}
        {% assign story = site.deep_dives | where: "url", feature.url | first %}
        <article class="research-card">
          <img class="research-card__image research-card__image--figure" src="{{ base_path }}/images/{{ story.social_image }}" width="{{ story.figure_width }}" height="{{ story.figure_height }}" alt="{{ story.figure_alt | escape }}" loading="lazy">
          <div class="research-card__body">
            <p class="card-kicker">{{ story.paper_authors }} · {{ story.paper_year }}</p>
            <h3>{{ feature.headline }}</h3>
            <p>{{ feature.finding }}</p>
            <a class="card-link" href="{{ base_path }}{{ story.url }}">Read the Deep Dive<span class="visually-hidden"> — {{ feature.headline | escape }}</span></a>
          </div>
        </article>
      {% endfor %}
    </div>
  </section>

  <section class="site-content home-themes" aria-labelledby="research-at-a-glance">
    <div class="section-heading">
      <h2 id="research-at-a-glance">Research themes</h2>
      <a class="card-link" href="{{ base_path }}/research/">Research overview</a>
    </div>
    <div class="research-grid">
      <div>
        <h3><a href="{{ base_path }}/research/accretion/">Planet formation</a></h3>
        <p>How do young planets gather gas from the disks around their stars?</p>
      </div>
      <div>
        <h3><a href="{{ base_path }}/research/irradiated-worlds/">Irradiated atmospheres</a></h3>
        <p>How does intense starlight change the temperature and chemistry of a brown dwarf?</p>
      </div>
      <div>
        <h3><a href="{{ base_path }}/research/time-domain-imaging/">Imaging and variability</a></h3>
        <p>What can changes in a planet’s light reveal about clouds and rotation?</p>
      </div>
    </div>
  </section>

  <section class="home-group" aria-labelledby="student-inquiry">
    <img src="{{ base_path }}/images/group-on-the-lawn-2025.jpg" width="1024" height="768" loading="lazy" alt="Our group on the UVA Lawn in April 2025">
    <div>
      <h2 id="student-inquiry">Our group at UVA</h2>
      <p>Our students and postdocs work with images, spectra, and physical models. I welcome inquiries from students interested in planet formation and planetary atmospheres.</p>
      <div class="button-row">
        <a class="site-button" href="{{ base_path }}/group/">Meet the group</a>
        <a class="site-button site-button--light" href="{{ base_path }}/group/#prospective-students">How to get involved</a>
      </div>
    </div>
  </section>

  <section class="site-content" aria-labelledby="latest-news">
    <div class="section-heading">
      <h2 id="latest-news">Latest news</h2>
      <a class="card-link" href="{{ base_path }}/news/">All news</a>
    </div>
    {% assign updates = site.data.news | sort: "date" | reverse %}
    {% for item in updates limit:3 %}
      <a class="home-update" href="{{ base_path }}/news/#{{ item.slug }}">
        <time datetime="{{ item.date }}">{{ item.period }}</time>
        <span>{{ item.title | escape }}</span>
      </a>
    {% endfor %}
  </section>

  <section class="site-content" aria-labelledby="teaching-preview">
    <div class="section-heading">
      <h2 id="teaching-preview">Teaching and mentoring</h2>
      <p>I teach students how we use observations and physical models to understand planets, stars, and galaxies.</p>
    </div>
    <div class="teaching-grid">
      <article class="teaching-card">
        <p class="card-kicker">ASTR 1250</p>
        <h3>Alien Worlds</h3>
        <p>Planets beyond the Solar System: how we find them and what we know about their properties.</p>
      </article>
      <article class="teaching-card">
        <p class="card-kicker">ASTR 5110</p>
        <h3>Astronomical Techniques</h3>
        <p>How astronomical instruments work, how we reduce their data, and how we interpret the measurements.</p>
      </article>
      <article class="teaching-card">
        <p class="card-kicker">Mentoring</p>
        <h3>Learn by doing</h3>
        <p>Students develop independent questions while working with images, spectra, time series, and models.</p>
      </article>
    </div>
    <p class="button-row"><a class="card-link" href="{{ base_path }}/teaching/">See teaching overview</a></p>
  </section>
</div>
