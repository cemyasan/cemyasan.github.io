---
layout: single
title: "Product Case Studies"
permalink: /product/
author_profile: true
excerpt: "Game product work by Cem Yasan: market analysis, economy and LiveOps design, test UA, and data-driven kill/iterate decisions in mobile games."
---

Alongside senior Unity engineering, I've worked on the product side of mobile games: co-running a hyper-casual studio that pitched and tested prototypes with publishers, acting as project lead and PM on a hybrid-casual RPG, and taking my own game from market analysis to live UA campaigns. My [master's thesis]({{ '/research/' | relative_url }}) is about evaluating hyper-casual designs before spending on user acquisition.

These case studies cover the product decisions. The engineering side of each project is linked from its page.

{% if site.categories.Product %}
{% assign cases = site.categories.Product | sort: 'order' %}
<div class="entries-list">
{% for post in cases %}
  {% include archive-single.html type="list" %}
{% endfor %}
</div>
{% else %}
*Case studies are being written up.*
{% endif %}

[Engineering portfolio →]({{ '/#portfolio' | relative_url }})
