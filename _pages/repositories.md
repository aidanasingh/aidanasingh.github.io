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

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>

<div class="mt-4">
  <p class="mb-2"><a href="https://github.com/aidan-stlabs">aidan-stlabs</a>, my work account at Standard Template Labs. Most of that work is in private repositories, so it shows here as contributions only.</p>
  <a href="https://github.com/aidan-stlabs">
    <img class="repo-img-light" style="max-width: 100%;" alt="aidan-stlabs contribution graph" src="https://ghchart.rshah.org/b509ac/aidan-stlabs">
    <img class="repo-img-dark" style="max-width: 100%; filter: invert(1) hue-rotate(180deg);" alt="aidan-stlabs contribution graph" src="https://ghchart.rshah.org/45b7d9/aidan-stlabs">
  </a>
</div>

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
