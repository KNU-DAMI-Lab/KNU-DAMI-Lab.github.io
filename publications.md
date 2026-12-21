---
layout: default
title: Publications
permalink: /publications/
---
# Publications
{% assign by_year = site.data.publications | group_by: "year" | sort: "name" | reverse %}
{% for y in by_year %}<h2>{{ y.name }}</h2><ul>{% for p in y.items %}{% include pub-item.html p=p %}{% endfor %}</ul>{% endfor %}
