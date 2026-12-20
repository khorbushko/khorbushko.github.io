---
layout: default
title: Tags
permalink: /tags/
description: "kyryl horbushko - posts indexed by tags"
---

{% assign sorted_tags = site.tags | sort %}
<h1 class="post-title">Tags</h1>

<div>
{% for tag in sorted_tags %}
  <a class="post-tag" href="{{ site.baseurl }}/tags/#{{ tag[0] | slugify }}">{{ tag[0] }} · {{ tag[1].size }}</a>
{% endfor %}
</div>

{% for tag in sorted_tags %}
<section class="tag-section" id="{{ tag[0] | slugify }}">
  <h2>{{ tag[0] }}</h2>
  <ul>
  {% for post in tag[1] %}
    <li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
  {% endfor %}
  </ul>
</section>
{% endfor %}
