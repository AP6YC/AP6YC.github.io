---
title: "Projects"
layout: single
permalink: /projects/
author_profile: true
classes: wide
excerpt: "Open-source software and educational resources for machine learning and clustering."
---

My projects turn research ideas into tools and learning resources. Explore the code, read the documentation, or follow the story behind each project.

## Software and learning resources

<div class="work-grid">
{% for project in site.data.projects %}{% include project-card.html project=project %}{% endfor %}
</div>

More work is available on [GitHub](https://github.com/AP6YC). For research papers behind these tools, see [Publications]({{ '/publications/' | relative_url }}).
