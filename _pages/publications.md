---
title: "Publications"
layout: single
permalink: /publications/
author_profile: true
toc: true
toc_sticky: true
excerpt: "Selected papers, preprints, and book work in Adaptive Resonance Theory and clustering."
---

Selected research in Adaptive Resonance Theory, clustering, and machine learning, with links to papers and accompanying software.

## Journal articles and preprints

{% for paper in site.data.publications %}
<article class="publication-entry">
  <h3>{{ paper.title | escape }}</h3>
  <p>{{ paper.authors | escape }}. {{ paper.year }}.</p>
  <p><em>{{ paper.venue | escape }}</em> · {{ paper.status | escape }}</p>
  <ul class="work-links">{% for link in paper.links %}<li><a href="{{ link[1] | relative_url }}">{{ link[0] | escape }}</a></li>{% endfor %}</ul>
  {% if paper.bibtex %}<details><summary>BibTeX citation</summary><pre><code>{{ paper.bibtex | escape }}</code></pre></details>{% endif %}
</article>
{% endfor %}

## Conference research

### WCCI / IJCNN 2026

Three accepted papers, described in my [conference announcement]({{ '/conferences/WCCI-2026/' | relative_url }}). The links below point to the submitted manuscripts.

- **[BinaryFuzzyART](https://linklings.s3.amazonaws.com/organizations/WCCI/wcci2026/submissions/stype114/KASoa-ijcnn_pap4984s2.pdf):** algorithm research with first author Niklas Melton.
- **[BFAMod](https://linklings.s3.amazonaws.com/organizations/WCCI/wcci2026/submissions/stype114/Sg4K5-ijcnn_pap4702s2.pdf):** a hardware implementation developed with undergraduate researchers on a hybrid FPGA–CPU–GPU architecture.
- **[FuzzyARTMAP adversarial robustness](https://linklings.s3.amazonaws.com/organizations/WCCI/wcci2026/submissions/stype114/a9Cc3-ijcnn_pap4655s2.pdf):** research into robustness under adversarial learning scenarios.

## Book in development

### The ART Book

A book project about Adaptive Resonance Theory algorithms and their applications, with hands-on exercises and notebooks.

[Explore the companion website](https://art-book-online.github.io) · [Read the background]({{ '/papers/art-book-online/' | relative_url }})

For presentations and professional activities, see [About / CV]({{ '/about/' | relative_url }}#talks-and-professional-activities).
