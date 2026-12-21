---
title: "Dr. Sasha Petrenko"
layout: single
author_profile: false
classes: wide
excerpt: "Machine learning researcher, research assistant professor, and aerospace engineer at Missouri S&T."
---

<p class="landing-intro">Research assistant professor at Missouri S&T.</p>

Welcome to the homepage of Dr. Sasha Petrenko, research assistant professor at the Missouri University of Science and Technology (Missouri S&T).
I have a Ph.D. in Computer Engineering and a background in Aerospace Engineering.
My work spans lifelong machine learning, Adaptive Resonance Theory, and clustering.

<p class="landing-actions"><a class="btn btn--primary" href="{{ '/projects/' | relative_url }}">Projects</a> <a class="btn" href="{{ '/publications/' | relative_url }}">Publications</a> <a class="btn" href="{{ '/about/' | relative_url }}">About Me / CV</a> <a class="btn" href="{{ '/assets/cv/cv.pdf' | relative_url }}">View CV (PDF)</a> <a class="btn" href="{{ '/assets/cv/cv.pdf' | relative_url }}" download="Sasha-Petrenko-CV.pdf">Download CV</a></p>

## Selected Work

<div class="work-grid">
{% assign selected_projects = site.data.projects | where: "featured", true %}
{% for project in selected_projects %}{% include project-card.html project=project compact=true %}{% endfor %}
</div>

[View all projects]({{ '/projects/' | relative_url }})

## Recent Writing

Research updates, conference reflections, and occasional detours into music and other interests.

<div class="recent-writing">
{% for post in site.posts limit:3 %}
<article>
  <p class="work-card__kind"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time></p>
  <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
  <p>{{ post.excerpt | strip_html | truncate: 220 }}</p>
</article>
{% endfor %}
</div>

[Read the blog]({{ '/posts/' | relative_url }})

## Get In Touch

Interested in my research or software? [Email me](mailto:petrenkos@mst.edu), explore my [GitHub](https://github.com/AP6YC), or read more about my [background and experience]({{ '/about/' | relative_url }}).
