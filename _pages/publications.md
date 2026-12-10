---
layout: page
permalink: /publications/
title: publications
description: Peer-reviewed publications, followed by current preprints and upcoming work, newest first. A short summary under each entry explains what the paper contributes. Full list also on <a href="https://scholar.google.com/citations?user=HCUeyg8AAAAJ&hl=en">Google Scholar</a>.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

{% include bib_search.liquid %}

<div class="publications">

<h2 class="bibliography-section">Peer-reviewed publications</h2>

{% bibliography --query @*[status=published] %}

<h2 class="bibliography-section">Preprints, manuscripts and upcoming work</h2>

{% bibliography --query @*[status=preprint] --group_by none %}

</div>
