---
layout: page
permalink: /publications/
title: Publications
description: Publications in reverse chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

See also my [Google Scholar profile](https://scholar.google.com/citations?user=44NDpMcAAAAJ&hl=en).

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

{% comment %}
Numbering: journals J, conference papers C, preprints P (newest = highest number).
Preprints are @article entries with abbr = {arXiv}; conference papers are @inproceedings.
{% endcomment %}
{% capture n_j %}{% bibliography_count --query @article[abbr!=arXiv] %}{% endcapture %}
{% capture n_c %}{% bibliography_count --query @inproceedings %}{% endcapture %}
{% capture n_p %}{% bibliography_count --query @article[abbr=arXiv] %}{% endcapture %}
<div class="publications numbered-publications" style="counter-reset: pub-j {{ n_j | strip | plus: 1 }} pub-c {{ n_c | strip | plus: 1 }} pub-p {{ n_p | strip | plus: 1 }};">

{% bibliography %}

</div>
