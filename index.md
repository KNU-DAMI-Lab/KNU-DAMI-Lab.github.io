---
layout: default
---
<section class="hero"{% if site.hero_image != "" %} style="background-image:linear-gradient(rgba(30,42,50,.55),rgba(30,42,50,.55)),url('{{ site.hero_image | relative_url }}')"{% endif %}>
  {% if site.hero_image == "" %}<span class="hero-note">연구실·캠퍼스 사진</span>{% endif %}
  <div class="container">
    <h1>{{ site.lab_name }}</h1>
    <p class="hero-tagline">{{ site.tagline }}</p>
    <p class="hero-dept">{{ site.department }}</p>
  </div>
</section>

<div class="container">
  <section class="block">
    {% include section-title.html text="Announcement" %}
    <ul class="announce">
      {% for n in site.data.news %}
      <li{% if n.gap_after %} class="gap-after"{% endif %}>{{ n.date }}: {{ n.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>
      {% endfor %}
    </ul>
  </section>

  <section class="block">
    {% include section-title.html text="About Us" %}
    <p>데이터 분석 및 기계 지능 연구실(DAMI Lab)은 기계학습과 인공지능 기술로 현실의 다양한 데이터를 분석해 그 안에 잠재된 지식을 발굴하고, 이를 통해 도메인 문제를 해결할 인사이트를 도출합니다. 또한 AI가 가진 문제를 해결하거나 AI로 사람들에게 도움이 되는 기술을 연구합니다.</p>
    <div class="cards">
      {% for a in site.data.research_areas %}
      <div class="card"><h3>{{ a.title }}</h3><p>{{ a.text }}</p></div>
      {% endfor %}
    </div>
    <p>대학원생과 대학원 진학을 희망하는 학부연구생을 모집하고 있습니다. <a href="{{ '/contact/' | relative_url }}">지원 안내 보기</a></p>
    {% include photo.html src=site.group_photo label="단체 사진" class="group-photo" %}
  </section>
</div>
