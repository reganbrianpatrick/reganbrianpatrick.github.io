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
<p><strong>Why we invested</strong></p>
{%- if p.why %}
<p>{{ p.why }}</p>
{%- else %}
<p class="todo">TODO(brian): why Service Ventures invested in {{ p.name }}, a few sentences.</p>
{%- endif %}
{%- assign related = site.posts | where_exp: "x", "x.companies contains p.slug" %}
{%- if related.size > 0 or p.links %}
<p><strong>More on {{ p.name }}</strong></p>
<ul class="clinks">
{%- for l in p.links %}
  <li><span class="ctype">{{ l.type }}</span> <a href="{{ l.url | relative_url }}">{{ l.title }}</a>{% if l.source %} — {{ l.source }}{% endif %}</li>
{%- endfor %}
{%- for x in related %}
  <li><span class="ctype">{% case x.kind %}{% when "interview" %}Interview{% when "demo" %}Demo{% when "research" %}Research{% else %}Article{% endcase %}</span> <a href="{{ x.url | relative_url }}">{{ x.title }}</a> — {{ x.date | date: "%B %Y" }}</li>
{%- endfor %}
</ul>
{%- endif %}
</section>
{% endfor %}
<hr>
<p class="center"><a href="{{ '/disclosures/' | relative_url }}">Disclosures</a></p>
