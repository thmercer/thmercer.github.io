---
last_modified_at: 2026-11-27
layout: default
title: Essays
permalink: /essays/
seo_title: "Essays by T. H. Mercer"
description: "Occasional essays by T. H. Mercer, speculative fiction author, on writing, publishing, AI, and whatever won't stay in the margins."
page_type: CollectionPage
---

<h1 class="sr-only">Essays — T. H. Mercer</h1>

<p class="site-intro">Occasional long-form pieces on writing, publishing, and whatever won't stay in the margins. Mostly I write <a href="/writing/">stories</a>.</p>

{% assign essay_posts = site.posts | where: "layout", "essay" %}
{% include post-list.html posts=essay_posts empty="Essays forthcoming." %}
