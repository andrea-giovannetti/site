---
layout: page
permalink: /publications/
title: Publications / WPs
description: Journal articles, working papers, and policy reports
nav: true
nav_order: 1
---

<div class="publications">

<h2>Journal articles</h2>
{% bibliography --query @*[keywords=journal] --group_by year --group_order descending %}

<h2>Working papers</h2>
{% bibliography --query @*[keywords=workingpaper] --group_by year --group_order descending %}

<h2>Policy reports and discussion papers</h2>
{% bibliography --query @*[keywords=report] --group_by year --group_order descending %}

</div>
