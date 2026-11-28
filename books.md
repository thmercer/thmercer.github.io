---
last_modified_at: 2026-11-27
layout: default
title: Books
permalink: /books/
seo_title: "Books by T. H. Mercer: Moral Arithmetic and Relay"
description: "Books by T. H. Mercer: Moral Arithmetic, a debut speculative fiction collection, and Relay, a near-future novella free as a serial."
page_type: CollectionPage
---

<h1 class="sr-only">Books — T. H. Mercer</h1>

{% comment %}
  Books are the publications.yml entries with `featured: true`. Short-story
  credits in anthologies and magazines live on /writing/ (Stories).
{% endcomment %}

<div class="books-page">

<p class="site-intro">My books. For short stories, free to read here and in anthologies, see <a href="{{ '/writing/' | relative_url }}">Stories</a>.</p>

{% assign featured = site.data.publications | where: "featured", true %}
{% for fp in featured %}
<section class="feature-block" aria-labelledby="books-feature-title-{{ forloop.index }}">
  <a href="{{ fp.landing | relative_url }}" class="feature-cover-link">
    <img
      class="feature-cover"
      src="{{ fp.cover | relative_url }}"
      alt="{{ fp.cover_alt }}"
      width="140"
      height="210"
      loading="lazy"
      decoding="async"
    >
  </a>
  <div class="feature-body">
    <h2 id="books-feature-title-{{ forloop.index }}" class="feature-title">
      <a href="{{ fp.landing | relative_url }}">{{ fp.title }}</a>
    </h2>
    <p class="feature-meta">{{ fp.subtitle }}{% if fp.date_label %} &middot; {{ fp.date_label }}{% endif %}</p>
    {% if fp.hook %}
    <p class="feature-hook">{{ fp.hook }}</p>
    {% endif %}
    <div class="feature-actions">
      <a href="{{ fp.landing | relative_url }}" class="btn-primary">{{ fp.feature_action | default: "Learn more" }}</a>
    </div>
  </div>
</section>
{% endfor %}

</div>
