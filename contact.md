---
layout: page
title: Contact
permalink: /contact/
---
<div class="two-col">
  <section>
    {% include section-title.html text="Location" %}
    <ul>
      <li>교수연구실: 공학6호관 502호</li>
      <li>학생연구실: 공학6호관 417호</li>
      <li>1, Kangwondaehak-gil, Chuncheon-si, Gangwon-do, Republic of Korea</li>
    </ul>
    <ul class="spaced"><li>Email: <a href="mailto:{{ site.email }}">{{ site.email }}</a></li></ul>
    <p class="small">온라인에서는 Slack으로 자유롭게 소통하며, 오프라인 논의도 언제든 가능합니다.</p>
  </section>
  <section>
    {% include section-title.html text="Research Topics" %}
    <p class="small">현재 진행 중이거나 진행 예정인 주제입니다.</p>
    <div class="tags">{% for t in site.data.research_topics %}<span class="tag">#{{ t }}</span>{% endfor %}</div>
  </section>
</div>

<section class="block">
  {% include section-title.html text="Research Environment" %}
  <ul>
    <li>RTX 6000 PRO GPU 9대 서버와 A6000 4대 서버 운영 (GPU·서버 추가 구매 예정)</li>
    <li>연구실 서버로 어려운 실험은 Google Cloud, Theta Cloud, Runpod 등 클라우드 활용, 상용 LLM API 비용 지원</li>
    <li>대학원생에게 Claude Max 5x 또는 ChatGPT Pro 구독 지원</li>
    <li>학부연구생·대학원생에게 기여에 따라 인건비와 연구 인센티브 지급</li>
    <li>정부·산학 연구 과제와 산학 프로젝트 진행</li>
  </ul>
</section>

<section class="block">
  {% include section-title.html text="Joining the Lab" %}
  <p>대학원생과 대학원 진학을 희망하는 학부연구생을 모집하고 있습니다. 관심 있는 학생은 이메일로 자유롭게 연락주세요.</p>
  <p>연구실 생활과 지원 사항은 <a href="{{ site.lab_guide_url }}">연구실 안내 문서</a>를 참고해주세요.</p>
  <a class="btn" href="mailto:{{ site.email }}">이메일로 문의하기</a>
</section>

<section class="block">
  {% include section-title.html text="For International Students" %}
  <p>As our lab is still establishing its internal systems and conducts all research activities and lab meetings in Korean, we are not yet fully prepared to accommodate non-Korean-speaking students.</p>
  <p>Therefore, we currently only consider students who are proficient in Korean (TOPIK Level 4 or above). Please also refer to the lab guide document linked above. Qualified candidates will be invited for an interview for final consideration.</p>
  <p>Thank you for your understanding.</p>
</section>
