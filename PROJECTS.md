# Adding a project

Create a Markdown file in this directory, for example `_projects/orbit-estimator.md`:

```markdown
---
layout: project
index: 3
title: Orbit Estimator
timespan: Jan 2025 – Mar 2025
areas:
  - Physics
  - Data Science / ML
summary: Estimate an orbit from noisy observations.
---

Write the project details here. The project title on the home page links to
this page.
```

Add a `timespan` field for the project dates. Use one or more of these labels
under `areas` for the project tags: `Systems Engineering`, `Physics`, and
`Data Science / ML`. Listing multiple areas marks a project as multidisciplinary.
Add a numeric `index` to control its position; lower numbers appear first.
Projects without an index are listed afterward in title order.
Projects are published at `/projects/<filename>/`.

Project pages use the same Minima theme, card border, and tag styling as the Projects
page. LaTeX math is supported through MathJax. Use `$E=mc^2$` for inline math
and `$$E=mc^2$$` for a centered display equation.

## Adding images

Keep each project's images in its own folder under
`assets/images/projects/<project-slug>/`. For example, an Orbit Estimator image
would live at `assets/images/projects/orbit-estimator/orbit-fit.png`. Reference
it from the project page with Liquid's `relative_url` filter so it also works when the
site is hosted under a GitHub Pages project path:

```markdown
![Orbit fit compared with observations]({{ '/assets/images/projects/orbit-estimator/orbit-fit.png' | relative_url }})
```

Use descriptive alt text in the square brackets. To size an image, add a
Kramdown attribute list immediately after it. For example, set its width to
50% while preserving its aspect ratio:

```markdown
![Orbit fit compared with observations]({{ '/assets/images/projects/orbit-estimator/orbit-fit.png' | relative_url }}){: style="width: 50%; height: auto;" }
```

You can use another percentage or set fixed dimensions, such as
`{: style="width: 640px; height: 400px; object-fit: contain;" }`. Images remain
constrained to the project content width.

## GitHub Pages and local preview

`_config.yml` contains the production host and repository path for GitHub Pages.
For a local preview, run:

```sh
bundle exec jekyll serve --config _config.yml,_config_local.yml
```

The local config clears the GitHub Pages path and points absolute URLs at
`http://localhost:4000`.
