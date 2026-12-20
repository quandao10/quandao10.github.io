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

  <div class="header-bar">
    <h1>{{ site.blog_name | default: site.title }}</h1>
    <h2>{{ site.blog_description | default: "Notes on generative modelling." }}</h2>
  </div>

  <ul class="post-list">
    {% for post in paginator.posts %}

    {% assign read_time = post.content | number_of_words | divided_by: 180 | plus: 1 %}
    {% assign year = post.date | date: "%Y" %}
    {% assign tags = post.tags | join: "" %}
    {% assign categories = post.categories | join: "" %}

    <li>
      <h3>
        <a class="post-title" href="{{ post.redirect | default: post.url | relative_url }}">{{ post.title }}</a>
      </h3>
      <p>{{ post.description }}</p>
      <p class="post-meta">
        {% if post.redirect %}Project page{% else %}{{ read_time }} min read{% endif %} &nbsp; &middot; &nbsp;
        {{ post.date | date: '%B %-d, %Y' }}
      </p>
      <p class="post-tags">
        <a href="{{ year | prepend: '/blog/' | prepend: site.baseurl }}">
          <i class="fas fa-calendar fa-sm"></i> {{ year }} </a>

        {% if tags != "" %}
        &nbsp; &middot; &nbsp;
        {% for tag in post.tags %}
        <a href="{{ tag | slugify | prepend: '/blog/tag/' | prepend: site.baseurl }}">
          <i class="fas fa-hashtag fa-sm"></i> {{ tag }}</a>
        {% unless forloop.last %}&nbsp;{% endunless %}
        {% endfor %}
        {% endif %}

        {% if categories != "" %}
        &nbsp; &middot; &nbsp;
        {% for category in post.categories %}
        <a href="{{ category | slugify | prepend: '/blog/category/' | prepend: site.baseurl }}">
          <i class="fas fa-tag fa-sm"></i> {{ category }}</a>
        {% unless forloop.last %}&nbsp;{% endunless %}
        {% endfor %}
        {% endif %}
      </p>
    </li>

    {% endfor %}
  </ul>

  {% include pagination.html %}

</div>
