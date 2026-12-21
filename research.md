---
layout: page
title: Research
permalink: /research/
---
<section class="block">
  {% include section-title.html text="Research Areas" %}
  <div class="cards">
    {% for a in site.data.research_areas %}
    <div class="card"><h3>{{ a.title }}</h3><p>{{ a.text }}</p></div>
    {% endfor %}
  </div>
</section>
<section class="block">
  {% include section-title.html text="Research Topics" %}
  <p class="muted">현재 진행 중이거나 진행 예정인 주제입니다.</p>
  <div class="tags">{% for t in site.data.research_topics %}<span class="tag">#{{ t }}</span>{% endfor %}</div>
</section>
