---
layout: default
title: News
permalink: /news/
---
# News
<ul>{% for n in site.data.news %}<li>{{ n.date }} — {{ n.text }}</li>{% endfor %}</ul>
