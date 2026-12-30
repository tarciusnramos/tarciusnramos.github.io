---
layout: page
permalink: /repositories/
title: Repositories
description: Selected open-source scientific software repositories on UNamur GitLab and GitHub.
nav: true
nav_order: 4
---

{% if site.data.repositories.gitlab_unamur_repos %}

## UNamur GitLab Repositories

<div class="row row-cols-1 g-4 mb-4">
  {% for repo in site.data.repositories.gitlab_unamur_repos %}
  <div class="col mb-3">
    <div class="card h-100 hoverable">
      <div class="card-body d-flex flex-column">
        <h3 class="card-title h5">
          <i class="fa-brands fa-gitlab me-1"></i>
          <a href="{{ repo.url }}" target="_blank" rel="noopener noreferrer">{{ repo.path }}</a>
        </h3>
        <p class="card-text flex-grow-1">{{ repo.description }}</p>
        <div class="d-flex justify-content-between align-items-center mt-2">
          <span class="badge rounded-pill font-weight-bold text-uppercase">{{ repo.language }}</span>
          {% if repo.paper_url %}
          <small><a href="{{ repo.paper_url }}" target="_blank" rel="noopener noreferrer">{{ repo.paper_label }}</a></small>
          {% endif %}
        </div>
      </div>
    </div>
  </div>
  {% endfor %}
</div>

{% endif %}

{% if site.data.repositories.github_repos %}

## GitHub Repositories

<div class="row row-cols-1 g-4 mb-4">
  {% for repo in site.data.repositories.github_repos %}
  <div class="col mb-3">
    <div class="card h-100 hoverable">
      <div class="card-body d-flex flex-column">
        <h3 class="card-title h5">
          <i class="fa-brands fa-github me-1"></i>
          <a href="{{ repo.url }}" target="_blank" rel="noopener noreferrer">{{ repo.path }}</a>
        </h3>
        <p class="card-text flex-grow-1">{{ repo.description }}</p>
        <div class="d-flex justify-content-between align-items-center mt-2">
          <span class="badge rounded-pill font-weight-bold text-uppercase">{{ repo.language }}</span>
          {% if repo.paper_url %}
          <small><a href="{{ repo.paper_url }}" target="_blank" rel="noopener noreferrer">{{ repo.paper_label }}</a></small>
          {% endif %}
        </div>
      </div>
    </div>
  </div>
  {% endfor %}
</div>

{% endif %}

---

## Code Profiles

- **UNamur GitLab:** [gitlab.unamur.be/tarciusnramos](https://gitlab.unamur.be/tarciusnramos)
- **GitHub:** [github.com/tarciusnramos](https://github.com/tarciusnramos)
- **GitLab:** [gitlab.com/tarciusnramos](https://gitlab.com/tarciusnramos)
