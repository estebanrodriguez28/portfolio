---
layout: page
title: Projects
---

<div class="projects-grid" markdown="1">

{% assign newest_projects = site.projects | reverse %}
{% for project in newest_projects %}
{% assign gh_url = "" %}
{% assign live_url = "" %}
{% assign external_url = "" %}
{% for link in project.links %}
{% if link.title == "Live" %}
{% assign live_url = link.url %}
{% endif %}
{% if link.title == "GitHub" %}
{% assign gh_url = link.url %}
{% endif %}
{% endfor %}

{% if live_url != "" %}
{% assign external_url = live_url %}
{% else %}
{% assign external_url = gh_url %}
{% endif %}

<div class="project" markdown="1">
![]({{project.image | relative_url }} )

<div class="project__content" markdown="1">

## [{{ project.title }}]( {{ external_url }} )

{{ project.description }}

<div class="project__tags">
<ul>
{% for tag in project.tags %}
  <li>{{ tag }}</li>
{% endfor %}
</ul>
</div>
<div class="project__links">

{% if live_url != "" %}
<a class="no-mark-external" href="{{ live_url }}" aria-label="Live site">
<span class="icon-new-tab"></span>
</a>
{% endif %}
<a class="no-mark-external" href="{{ gh_url }}" aria-label="GitHub repository">
<span class="icon-github"></span>
</a>

</div>
</div>
<a class="view" href="{{ external_url }}"></a>
</div>

{% endfor %}

</div>
