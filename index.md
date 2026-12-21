---
layout: default
---
# DAMI Lab
강원대학교 DAMI 연구실 홈페이지입니다. (피그마 디자인 반영 전 임시 화면)

## News
<ul>{% for n in site.data.news limit:5 %}<li>{{ n.date }} — {{ n.text }}</li>{% endfor %}</ul>
