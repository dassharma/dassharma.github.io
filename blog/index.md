---
layout: blog
title: Blog
permalink: /blog/
description: "Articles by Tamit Kumar Das Sharma on SAP, ABAP, and cloud architecture, originally published on SAP Community."
---

<h1 class="blog-title">Blog</h1>
<p class="blog-intro">Notes on SAP, ABAP, and cloud architecture, originally published on SAP Community.</p>

<div class="blog-list">
{%- for post in site.posts -%}
  <article class="blog-card">
    <a class="blog-card-thumb" href="{{ post.url | relative_url }}">
      <img src="{{ post.image | relative_url }}" alt="{{ post.image_alt | default: post.title | escape }}">
    </a>
    <div class="blog-card-body">
      <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
      <time class="blog-card-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
      <p class="blog-card-excerpt">{{ post.excerpt | strip_html | strip }}</p>
    </div>
  </article>
{%- endfor -%}
</div>
