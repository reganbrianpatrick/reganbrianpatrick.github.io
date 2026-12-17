---
title: "Fintech investments"
permalink: /investments/
description: "Fintech companies Service Ventures has invested in, with what each does for credit unions and community banks, and related writing by Brian Regan."
---
{%- assign s = site.data.settings -%}
<p>Companies <a href="{{ s.fund_url }}">Service Ventures</a> has invested in, listed alphabetically.</p>
<p class="meta">{% for p in site.data.partners %}<a href="#{{ p.slug }}">{{ p.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
{% for p in site.data.partners %}
<h2 id="{{ p.slug }}">{{ p.name }}</h2>
{%- if p.description %}
<p>{{ p.description }}</p>
{%- else %}
<p class="todo">TODO(brian): one paragraph on what {{ p.name }} does and who it serves.</p>
{%- endif %}
<p>Website: <a href="{{ p.url }}">{{ p.url | remove: "https://" | remove: "http://" | remove: "www." | split: "/" | first }}</a></p>
<h3>Why we invested</h3>
{%- if p.why_url %}
{%- assign wp = site.posts | where: "url", p.why_url | first %}
<p><a href="{{ p.why_url | relative_url }}">{{ wp.title | default: "Why we invested" }}</a></p>
{%- else %}
<p class="todo">TODO(brian): why Service Ventures invested in {{ p.name }}, a few sentences.</p>
{%- endif %}
{%- assign related = site.posts | where_exp: "x", "x.companies contains p.slug" %}
{%- if related.size > 0 %}
<h3>Writing about {{ p.name }}</h3>
{% include post-list.html posts=related %}
{%- endif %}
{% endfor %}
<hr>
<p class="center"><a href="{{ '/disclosures/' | relative_url }}">Disclosures</a></p>
