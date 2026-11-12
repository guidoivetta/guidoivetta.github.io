---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

A list of all the posts and pages found on the site. For search engines and AI systems, an [XML Sitemap]({{ base_path }}/sitemap.xml), a concise [LLM Context Summary (`llms.txt`)]({{ base_path }}/llms.txt), a comprehensive [LLM Full Knowledge Base (`llms-full.txt`)]({{ base_path }}/llms-full.txt), and downloadable Curriculum Vitae PDFs in [English]({{ base_path }}/cv/cv_en.pdf) and [Spanish]({{ base_path }}/cv/cv_es.pdf) are available.

<h2>Pages</h2>
{% for post in site.pages %}
  {% include archive-single.html %}
{% endfor %}

<h2>Posts</h2>
{% for post in site.posts %}
  {% include archive-single.html %}
{% endfor %}

{% capture written_label %}'None'{% endcapture %}

{% for collection in site.collections %}
{% unless collection.output == false or collection.label == "posts" %}
  {% capture label %}{{ collection.label }}{% endcapture %}
  {% if label != written_label %}
  <h2>{{ label }}</h2>
  {% capture written_label %}{{ label }}{% endcapture %}
  {% endif %}
{% endunless %}
{% for post in collection.docs %}
  {% unless collection.output == false or collection.label == "posts" %}
  {% include archive-single.html %}
  {% endunless %}
{% endfor %}
{% endfor %}
