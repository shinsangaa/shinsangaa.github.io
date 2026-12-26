---
title: "주제별 공부"
permalink: /topics/
author_profile: true
---

**학습 기록을 주제별**로 모았습니다.

{% assign cat = site.categories["llm-agent"] | sort: "date" %}
<h2 id="llm-agent">LLM 기초</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

{% assign cat = site.categories["python"] | sort: "date" %}
<h2 id="python">Python 기초</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

{% assign cat = site.categories["data-analysis"] | sort: "date" %}
<h2 id="data-analysis">데이터 분석 · 시각화</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

{% assign cat = site.categories["machine-learning"] | sort: "date" %}
<h2 id="machine-learning">머신러닝</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

{% assign cat = site.categories["deep-learning"] | sort: "date" %}
<h2 id="deep-learning">딥러닝</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

{% assign cat = site.categories["llm-service"] | sort: "date" %}
<h2 id="llm-service">LLM 서비스 · 멀티 에이전트</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

{% assign cat = site.categories["data-engineering"] | sort: "date" %}
<h2 id="data-engineering">DB · 빅데이터</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

{% assign cat = site.categories["projects"] | sort: "date" %}
<h2 id="projects">프로젝트 · 실습 기획</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

{% assign cat = site.categories["aice-associate"] | sort: "date" %}
<h2 id="aice-associate">AICE Associate</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

{% assign cat = site.categories["intel-ai"] | sort: "date" %}
<h2 id="intel-ai">인텔 AI for X 실무 프로젝트</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

{% assign cat = site.categories["computer-architecture"] | sort: "date" %}
<h2 id="computer-architecture">컴퓨터 구조</h2>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a> <small>{{ p.date | date: "%Y.%m.%d" }}</small></li>{% endfor %}</ul>

---

### 기타 기록

{% assign cat = site.categories["python-library"] | sort: "date" %}
<h3 id="python-library">파이썬 라이브러리</h3>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a></li>{% endfor %}</ul>

{% assign cat = site.categories["study-notes"] | sort: "date" %}
<h3 id="study-notes">수업 메모 · 참고 키워드</h3>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a></li>{% endfor %}</ul>

{% assign cat = site.categories["error-notes"] | sort: "date" %}
<h3 id="error-notes">오류 노트</h3>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a></li>{% endfor %}</ul>

{% assign cat = site.categories["reading"] | sort: "date" %}
<h3 id="reading">뉴스 · 읽을거리</h3>
<ul class="topic-list">{% for p in cat %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a></li>{% endfor %}</ul>
