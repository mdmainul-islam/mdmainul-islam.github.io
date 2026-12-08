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

{% capture pub_count %}{% bibliography_count %}{% endcapture %}
<div class="publications numbered-publications" style="counter-reset: pub-number {{ pub_count | strip | plus: 1 }};">

{% bibliography %}

</div>
