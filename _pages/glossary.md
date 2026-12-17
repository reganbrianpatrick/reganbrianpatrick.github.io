---
title: Glossary
permalink: /glossary/
description: "Definitions of venture capital, fintech and credit union terms used on eightlake.com."
# Hidden from the sitemap until it has terms.
sitemap: false
---
{%- assign terms = site.data.glossary | sort: "term" -%}
{%- if terms.size == 0 %}
<p>No terms yet.</p>
{%- else %}
<dl class="glossary">
{%- for g in terms %}
  <dt id="{{ g.id }}">{{ g.term }}</dt>
  <dd>{{ g.definition | markdownify | remove: "<p>" | remove: "</p>" | strip }}{% if g.see %} <a href="{{ g.see | relative_url }}">More</a>{% endif %}</dd>
{%- endfor %}
</dl>
{%- endif %}
