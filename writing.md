---
last_modified_at: 2026-11-27
layout: default
title: Stories
permalink: /writing/
seo_title: "Short Stories by T. H. Mercer: Free to Read and in Anthologies"
description: "Speculative short fiction by T. H. Mercer: stories free to read on the site, including Pest Control and Within Reach, plus anthology and magazine credits."
page_type: CollectionPage
# Emits a JSON-LD node per published credit (see _includes/jsonld.html).
list_credits: true
---

<h1 class="sr-only">Stories — T. H. Mercer</h1>

<p class="site-intro">All my short fiction: the stories you can read here free, right now, and the ones in anthologies and magazines. For the collection <em>Moral Arithmetic</em> and the serial <em>Relay</em>, see <a href="/books/">Books</a>.</p>

<h2 class="work-section-heading">Free to read here</h2>

{% assign story_posts = site.posts | where: "layout", "story" %}
{% assign onsite_posts = story_posts | where_exp: "p", "p.link == nil" | sort: "date" | reverse %}
{% assign gated_posts = story_posts | where_exp: "p", "p.link != nil" | sort: "date" | reverse %}
{% assign posts = onsite_posts | concat: gated_posts %}
{% include post-list.html posts=posts show_reprint=true empty="Stories forthcoming." %}

{% assign pubs = site.data.publications | where_exp: "p", "p.featured != true" %}
{% assign pubs_out = pubs | where: "status", "out" | sort: "date" | reverse %}
{% assign pubs_soon = pubs | where_exp: "p", "p.status != 'out'" | sort: "date" %}

{% if pubs_out.size > 0 %}
<h2 class="work-section-heading">In anthologies and magazines</h2>
{% include pub-entry.html pubs=pubs_out heading_level="h3" %}
{% endif %}

{% if pubs_soon.size > 0 %}
<h2 class="work-section-heading">Coming soon</h2>
{% include pub-entry.html pubs=pubs_soon heading_level="h3" %}
{% endif %}

<p class="fiction-newsletter-note">I announce new stories on the <a href="/free/?from=/writing/">mailing list</a>, and new subscribers get {{ site.magnet.gets }}. I also write the occasional <a href="/essays/">essay</a>.</p>
