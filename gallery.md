---
layout: page
title: Gallery
permalink: /gallery/
---
<p class="lead">연구실의 순간들을 연도별로 모았습니다.</p>
{% for y in site.data.gallery %}
<section class="block">
  {% include section-title.html text=y.year %}
  <div class="gallery cols-{{ y.columns | default: 4 }}">
    {% for it in y.items %}
    <figure>
      {% include photo.html src=it.image label="사진" class="gallery-photo" %}
      {% if it.caption %}<figcaption>{{ it.caption }}</figcaption>{% endif %}
    </figure>
    {% endfor %}
  </div>
</section>
{% endfor %}
