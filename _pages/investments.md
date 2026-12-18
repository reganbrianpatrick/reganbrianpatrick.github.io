---
title: "Fintech investments"
permalink: /investments/
description: "Fintech companies Service Ventures has invested in, with what each does for credit unions and community banks, and related writing by Brian Regan."
---
{%- assign s = site.data.settings -%}
<p>Companies <a href="{{ s.fund_url }}">Service Ventures</a> has invested in, listed alphabetically.</p>
<p class="meta">{% for p in site.data.partners %}<a href="#{{ p.slug }}">{{ p.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
{% for p in site.data.partners %}
<section class="company" id="{{ p.slug }}">
<h2>{{ p.name }}</h2>
<p class="meta"><a href="{{ p.url }}">{{ p.url | remove: "https://" | remove: "http://" | remove: "www." | split: "/" | first }}</a>{% if p.category %} · {{ p.category }}{% endif %}{% if p.invested %} · Invested {{ p.invested }}{% endif %}</p>
{%- if p.description %}
<p>{{ p.description }}</p>
{%- else %}
<p class="todo">TODO(brian): one paragraph on what {{ p.name }} does and who it serves.</p>
{%- endif %}
<p><strong>Why we invested:</strong>
{%- if p.why_url %}
{%- assign wp = site.posts | where: "url", p.why_url | first %} <a href="{{ p.why_url | relative_url }}">{{ wp.title | default: "Read the investment note" }}</a>
{%- elsif p.why %} {{ p.why }}
{%- else %} <span class="todo">TODO(brian): a few sentences, or link a post.</span>
{%- endif %}</p>
{%- assign related = site.posts | where_exp: "x", "x.companies contains p.slug" %}
{%- assign more = 0 %}{% for x in related %}{% unless x.url == p.why_url %}{% assign more = more | plus: 1 %}{% endunless %}{% endfor %}
{%- if more > 0 or p.links %}
<p><strong>More on {{ p.name }}</strong></p>
<ul class="clinks">
{%- for l in p.links %}
  <li><span class="ctype">{{ l.type }}</span> <a href="{{ l.url | relative_url }}">{{ l.title }}</a>{% if l.source %} — {{ l.source }}{% endif %}</li>
{%- endfor %}
{%- for x in related %}{% unless x.url == p.why_url %}
  <li><span class="ctype">{% case x.kind %}{% when "interview" %}Interview{% when "demo" %}Demo{% when "research" %}Research{% else %}Article{% endcase %}</span> <a href="{{ x.url | relative_url }}">{{ x.title }}</a> — {{ x.date | date: "%B %Y" }}</li>
{%- endunless %}{% endfor %}
</ul>
{%- endif %}
</section>
{% endfor %}
<hr>
<p class="center"><a href="{{ '/disclosures/' | relative_url }}">Disclosures</a></p>
