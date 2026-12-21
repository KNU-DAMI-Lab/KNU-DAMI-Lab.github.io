---
layout: page
title: Publications
permalink: /publications/
---
<p class="muted pub-note">* corresponding author</p>
<div class="filters" role="tablist">
  <button class="filter active" data-filter="all">All</button>
  <button class="filter" data-filter="intl">International</button>
  <button class="filter" data-filter="domestic">Domestic</button>
</div>

{% assign by_year = site.data.publications | group_by: "year" | sort: "name" | reverse %}
{% for y in by_year %}
<section class="pub-year" data-year>
  {% include section-title.html text=y.name %}
  <ul class="pubs">
    {% for pub in y.items %}
    <li class="pub" data-cat="{% if pub.type == 'Domestic' %}domestic{% else %}intl{% endif %}">
      <strong>{% if pub.link %}<a href="{{ pub.link }}">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %}</strong>
      <span class="pub-authors">{{ pub.authors }}</span>
      <span class="pub-venue"><em>{{ pub.venue }}</em> <span class="badge">{{ pub.type }}</span></span>
    </li>
    {% endfor %}
  </ul>
</section>
{% endfor %}

<section class="block">
  {% include section-title.html text="Blog Posts" %}
  <ul>{% for b in site.data.blog_posts %}<li><a href="{{ b.url }}">{{ b.title }}</a> — {{ b.meta }}</li>{% endfor %}</ul>
</section>

<script>
document.querySelectorAll('.filter').forEach(function (btn) {
  btn.addEventListener('click', function () {
    var f = btn.dataset.filter;
    document.querySelectorAll('.filter').forEach(function (b) { b.classList.toggle('active', b === btn); });
    document.querySelectorAll('.pub').forEach(function (li) { li.hidden = !(f === 'all' || li.dataset.cat === f); });
    document.querySelectorAll('[data-year]').forEach(function (sec) { sec.hidden = !sec.querySelector('.pub:not([hidden])'); });
  });
});
</script>
