---
layout: page
permalink: /repositories/
title: repositories
nav: true
nav_order: 3
---

## GitHub profiles

<ul>
{% for user in site.data.repositories.github_users %}
  <li><a href="https://github.com/{{ user }}">{{ user }}</a></li>
{% endfor %}
</ul>

## GitHub repositories

<ul>
{% for repo in site.data.repositories.github_repos %}
  <li><a href="https://github.com/{{ repo }}">{{ repo }}</a></li>
{% endfor %}
</ul>
