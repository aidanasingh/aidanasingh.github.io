---
layout: page
permalink: /repositories/
title: repositories
description: My GitHub and repositories I work on
nav: true
nav_order: 4
---

{% if site.data.repositories.github_users %}

## GitHub users

{% for user in site.data.repositories.github_users %}
<div class="mb-4">
  <p class="mb-2"><a href="https://github.com/{{ user }}">{{ user }}</a>: {{ site.data.repositories.github_user_notes[user] }}</p>
  <a href="https://github.com/{{ user }}">
    <img class="repo-img-light" style="max-width: 100%;" alt="{{ user }} contribution graph" src="https://ghchart.rshah.org/b509ac/{{ user }}">
    <img class="repo-img-dark" style="max-width: 100%; filter: invert(1) hue-rotate(180deg);" alt="{{ user }} contribution graph" src="https://ghchart.rshah.org/45b7d9/{{ user }}">
  </a>
</div>
{% endfor %}

---

{% if site.repo_trophies.enabled %}
{% for user in site.data.repositories.github_users %}
{% if site.data.repositories.github_users.size > 1 %}

  <h4>{{ user }}</h4>
  {% endif %}
  <div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo_trophies.liquid username=user %}
  </div>

---

{% endfor %}
{% endif %}
{% endif %}

{% if site.data.repositories.github_repos %}

## GitHub Repositories

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}
