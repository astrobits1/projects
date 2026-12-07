---
layout: page
title: Personal Projects
permalink: /
---

{{ site.projects_intro | escape }}

<style>
  /* Minima's default content wrapper is narrow; use the available viewport. */
  .page-content .wrapper {
    max-width: 1400px;
    padding-left: 1rem;
    padding-right: 1rem;
    text-align: center;
  }

  .project-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, 25.5rem);
    grid-auto-rows: 16rem;
    gap: 1rem;
    margin: 1.5rem 0;
    justify-content: center;
  }

  .project-card {
    box-sizing: border-box;
    width: min(25.5rem, 100%);
    height: 16rem;
    display: flex;
    flex-direction: column;
    gap: 0.7rem;
    text-align: left;
    font-size: 0.95rem;
    padding: 1.25rem;
    border: 1px solid var(--card-border);
    border-radius: 0.6rem;
    background: var(--surface);
  }

  /* The card's flex display overrides the browser's default [hidden] rule. */
  .project-card[hidden] { display: none; }

  .project-card h2 {
    margin: 0;
    font-size: 1.2rem;
  }

  .project-card p { margin: 0; }
  .project-timespan { color: var(--muted); font-size: 0.9rem; }
  .project-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; }
  .project-tag {
    padding: 0.2rem 0.55rem;
    border-radius: 999px;
    background: var(--tag-bg);
    color: var(--tag-text);
    font-size: 0.8rem;
  }

  .project-filter { margin: 1.25rem 0; }
  .project-filter label { font-weight: 600; margin-right: 0.5rem; }
  .project-filter select { max-width: 100%; }
</style>

{% assign indexed_projects = site.projects | where_exp: "project", "project.index != nil" | sort: "index" %}
{% assign unindexed_projects = site.projects | where_exp: "project", "project.index == nil" | sort: "title" %}
{% assign projects = indexed_projects | concat: unindexed_projects %}
{% assign all_areas = site.projects | map: "areas" | join: "|" | split: "|" | uniq | sort %}
<div class="project-filter">
  <label for="project-area-filter">Filter by</label>
  <select id="project-area-filter">
    <option value="all">All tags</option>
    {% for area in all_areas %}
    <option value="{{ area | slugify }}">{{ area | escape }}</option>
    {% endfor %}
  </select>
</div>

<div class="project-grid">
  {% for project in projects %}
  <article class="project-card" data-tags="{% for area in project.areas %}|{{ area | slugify }}{% endfor %}|">
    <h2><a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a></h2>
    <p>{{ project.summary | default: project.excerpt | strip_html | normalize_whitespace | escape }}</p>
    {% if project.timespan %}<p class="project-timespan">{{ project.timespan | escape }}</p>{% endif %}
    {% if project.areas %}
    <div class="project-tags" aria-label="Project tags">
      {% for area in project.areas %}<span class="project-tag">{{ area | escape }}</span>{% endfor %}
    </div>
    {% endif %}
  </article>
  {% else %}
  <p>No projects yet. Add a Markdown file to <code>_projects/</code> to list it here.</p>
  {% endfor %}
</div>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    var filter = document.getElementById("project-area-filter");
    var cards = document.querySelectorAll(".project-card");
    if (!filter) return;

    filter.addEventListener("change", function () {
      var selectedTag = filter.value;
      cards.forEach(function (card) {
        var tags = card.dataset.tags || "";
        card.hidden = selectedTag !== "all" && !tags.includes("|" + selectedTag + "|");
      });
    });
  });
</script>
