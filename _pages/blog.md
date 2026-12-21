---
layout: default
permalink: /blog/
title: blog
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 5
  sort_field: date
  sort_reverse: true
  trail:
    before: 1
    after: 3
---

<div class="post">

  <header class="post-header">
    <h1 class="post-title">{{ site.blog_name | default: site.title }}</h1>
    <p class="post-description">{{ site.blog_description | default: "Notes on generative modelling." }}</p>
  </header>

  <div class="blog-list">
    {% for post in paginator.posts %}
    {% assign read_time = post.content | number_of_words | divided_by: 180 | plus: 1 %}
    <a class="blog-item{% unless post.cover %} no-cover{% endunless %}" href="{{ post.redirect | default: post.url | relative_url }}">
      {% if post.cover %}
      <span class="blog-cover">{% if post.cover_video %}<video src="{{ post.cover_video | relative_url }}" poster="{{ post.cover | relative_url }}" width="960" height="540" autoplay muted loop playsinline aria-hidden="true"></video>{% else %}<img src="{{ post.cover | relative_url }}" alt="" width="960" height="540">{% endif %}</span>
      {% endif %}
      <span class="blog-item-body">
        <span class="blog-item-meta">{{ post.date | date: "%B %-d, %Y" }} &middot; {% if post.redirect %}Project page{% else %}{{ read_time }} min read{% endif %}</span>
        <h2 class="blog-item-title">{{ post.title }}</h2>
        <span class="blog-item-text">{{ post.description }}</span>
        {% if post.tags.size > 0 %}
        <span class="blog-item-tags">{% for tag in post.tags %}<span>{{ tag | replace: "-", " " }}</span>{% endfor %}</span>
        {% endif %}
      </span>
    </a>
    {% endfor %}
  </div>

  {% include pagination.html %}

  <script>
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    Array.prototype.forEach.call(document.querySelectorAll('.blog-cover video'), function (v) { v.removeAttribute('autoplay'); v.pause(); });
  }
  </script>

</div>
