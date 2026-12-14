---
title: Tools
permalink: /tools/
lede: Ready-to-run tools on Apify. Each one has a free trial, a ready-made example and plain pay-per-result pricing.
---
{% assign groups = "leads|Business and company data;listings|Property, cars and classifieds;research|Research;content|Content and AI" | split: ";" %}
{% for g in groups %}{% assign parts = g | split: "|" %}
<section class="tool-group" markdown="0">
  <h2>{{ parts[1] }}</h2>
  <div class="tool-list">
  {% for item in site.data.actors %}{% assign a = item[1] %}{% if a.group == parts[0] %}
    <a class="tool-ref" href="https://apify.com/snappytools/{{ item[0] }}">
      <img src="{{ '/assets/img/actors/' | append: item[0] | append: '.png' | relative_url }}" alt="" width="44" height="44" loading="lazy">
      <span class="tool-ref-body">
        <span class="tool-ref-name">{{ a.name }}</span>
        <span class="tool-ref-summary">{{ a.summary }}</span>
      </span>
      <span class="tool-ref-link">View on Apify <span aria-hidden="true">→</span></span>
    </a>
  {% endif %}{% endfor %}
  </div>
</section>
{% endfor %}

<p class="tools-all">All tools, including APIs for AI agents: <a href="https://apify.com/snappytools">apify.com/snappytools</a></p>
