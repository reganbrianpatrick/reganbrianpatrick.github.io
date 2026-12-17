---
title: About
permalink: /about/
description: "About Brian Regan, General Partner at Service Ventures: background, career, investment focus and how to get in touch."
---
{% assign s = site.data.settings %}
<p>{{ s.about }}</p>

<p class="todo">TODO(brian): longer bio, two to four paragraphs, in your own words.</p>

{% include currently.html placeholder=true %}

<h2 id="career">Career</h2>
{% include career.html %}

<h2 id="thesis">Investment thesis</h2>
<p class="todo">TODO(brian): what Service Ventures invests in and why, in a few sentences.</p>

<h2 id="contact">Get in touch</h2>
<p class="todo">TODO(brian): what you want people to contact you about (founders raising, credit unions, speaking, and so on).</p>
<p>Email <a href="mailto:{{ s.email }}">{{ s.email }}</a> or find me on <a href="{{ s.linkedin }}">LinkedIn</a>. See also the <a href="{{ '/disclosures/' | relative_url }}">disclosures</a>.</p>
