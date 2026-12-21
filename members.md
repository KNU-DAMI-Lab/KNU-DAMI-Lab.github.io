---
layout: page
title: People
permalink: /people/
---
{% assign p = site.data.people %}
<section class="block">
  {% include section-title.html text="Faculty" %}
  {% for f in p.faculty %}
  <div class="faculty">
    {% include photo.html src=f.photo label="교수 사진" class="faculty-photo" %}
    <div>
      <h3 class="faculty-name">{{ f.name }} <span>({{ f.name_ko }})</span></h3>
      <p class="muted">{{ f.title }}</p>
      <ul>
        <li>Office: {{ f.office }}</li>
        <li>Phone: {{ f.phone }}</li>
        <li>Email: <a href="mailto:{{ f.email }}">{{ f.email }}</a></li>
        <li>{% for l in f.links %}<a href="{{ l.url }}">{{ l.label }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</li>
      </ul>
      <p class="bio">{{ f.bio }}</p>
    </div>
  </div>
  {% endfor %}
</section>

{% assign groups = "phd:Ph.D. Students,master:Master's Students,undergraduate:Undergraduate Students" | split: "," %}
{% for g in groups %}
{% assign key = g | split: ":" | first %}
{% assign label = g | split: ":" | last %}

{% if key == "phd" or key == "master" %}
  {% assign members = p.graduate[key] %}
{% else %}
  {% assign members = p[key] %}
{% endif %}

{% if members and members.size > 0 %}



<section class="block">
  {% include section-title.html text=label %}
  <div class="people-grid">
    {% for m in members %}
    <div class="person">
      {% include photo.html src=m.photo label=m.name class="person-photo" %}
      <h4>{{ m.name }}</h4>
      <p class="muted">{% if m.degree %}{{ m.degree }}<br>{% endif %}{{ m.dept }}</p>
      <p class="links">{% if m.email != "" %}<a href="mailto:{{ m.email }}">Email</a>{% else %}<a href="#">Email</a>{% endif %} · {% if m.github != "" %}<a href="{{ m.github }}">GitHub</a>{% else %}<a href="#">GitHub</a>{% endif %}</p>
    </div>
    {% endfor %}
  </div>
</section>
{% endif %}
{% endfor %}

{% if p.alumni.size > 0 %}
<section class="block">
  {% include section-title.html text="Alumni" %}
  <ul>{% for a in p.alumni %}<li>{{ a.name }}, {{ a.role }}{% if a.email %} (<a href="mailto:{{ a.email }}">{{ a.email }}</a>){% endif %}</li>{% endfor %}</ul>
</section>
{% endif %}
