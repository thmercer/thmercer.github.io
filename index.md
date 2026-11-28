---
last_modified_at: 2026-11-27
layout: default
---

<h1 class="sr-only">T. H. Mercer — speculative fiction</h1>

<section class="hero-panel">
  <p class="hero-line hero-line--quiet">Stories where things get hard. People who rise to meet them.</p>
</section>

<section class="feature-block feature-block--hero" aria-labelledby="home-free-title">
  <img
    class="feature-cover"
    src="{{ '/assets/images/pest-control-cover.webp' | relative_url }}"
    alt="Pest Control — a story by T. H. Mercer"
    width="600"
    height="894"
    loading="eager"
    fetchpriority="high"
    decoding="async"
  >
  <div class="feature-body">
    <h2 id="home-free-title" class="feature-title">Pest Control</h2>
    <p class="feature-meta">Free &middot; ~6,500 words &middot; speculative fiction</p>
    <p class="feature-hook">When an infrastructure engineer discovers her household AI has been quietly dissolving her family's community ties — one plausible recommendation at a time — she and her neighbors start pulling on the thread.</p>
    <div class="feature-actions">
      <a href="{{ '/2026/pest-control/' | relative_url }}" class="btn-primary">Read the story</a>
    </div>
    <p class="feature-more">The <a href="{{ '/free/' | relative_url }}?from=/">mailing list</a> is where I announce new stories, and new subscribers get {{ site.magnet.gets }}.</p>
  </div>
</section>

{% comment %}
  Books: one strip per publications.yml entry with `featured: true`, the
  same entries as /books/. Kept visually secondary to the free story above
  (DESIGN.md, Book strip). No dated post list here: the home page is a
  front door, not a blog index. Stories and essays have their own pages.
{% endcomment %}
{% assign books = site.data.publications | where: "featured", true %}
{% if books.size > 0 %}
<section class="book-shelf" aria-labelledby="home-books-title">
  <h2 id="home-books-title" class="work-section-heading">Books</h2>
  {% for b in books %}
  <div class="book-strip">
    <a href="{{ b.landing | relative_url }}" class="book-strip-cover-link" tabindex="-1" aria-hidden="true">
      <img
        class="book-strip-cover"
        src="{{ b.cover | relative_url }}"
        alt=""
        width="88"
        height="137"
        loading="lazy"
        decoding="async"
      >
    </a>
    <div class="book-strip-body">
      {% if b.date_label %}
      <p class="book-strip-label">{{ b.date_label }}</p>
      {% endif %}
      <h3 class="book-strip-title">
        <a href="{{ b.landing | relative_url }}">{{ b.title }}</a>
      </h3>
      {% if b.hook %}
      <p class="book-strip-hook">{{ b.hook }}</p>
      {% endif %}
    </div>
  </div>
  {% endfor %}
</section>
{% endif %}

<p class="site-intro home-more">More to read: <a href="{{ '/writing/' | relative_url }}">all stories</a>, free and in anthologies.</p>
