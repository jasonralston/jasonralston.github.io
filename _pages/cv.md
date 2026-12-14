---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---
<p>
  <a href="{{ site.baseurl }}/files/Ralston_CV.pdf" target="_blank" rel="noopener">
    Download CV (PDF)
  </a>
</p>

{% include base_path %}

Education
======
* Ph.D. in Economics, University of California, Irvine, 2018
* B.S. in Mathematics and Economics, University of Kansas, 2013

Work experience
======
* September 2026 - Present: Associate Professor
  * Department of Economics
  * Whitman College

* August 2020 - September 2026: Assistant Professor
  * Department of Economics
  * Whitman College

* July 2018 - June 2020: Postdoctoral Research Associate
  * Department of Economics
  * Hankamer Business School
  * Baylor University

Research
======

{% include research-list.html compact=true %}

Teaching
======

<ul>
{% for course in site.teaching reversed %}
  <li><a href="{{ course.url }}">{{ course.title | escape }}</a></li>
{% endfor %}
</ul>
