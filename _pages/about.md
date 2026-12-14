---
layout: about
title: Home
permalink: /
subtitle: Computer Science Major | Information Science Minor

profile:
  align: right
  image: yasmin.jpg
  image_circular: false
  more_info:

selected_papers: false
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false
---

## Hi, I'm Yasmin!

I'm a Computer Science major with a minor in Information Science at the University of Pittsburgh. I have interests in cybersecurity, particularly network security, vulnerability management, and protecting computer systems. 

## Technical Interests

- Cybersecurity
- Network Security
- Vulnerability Management
- Secure Software Development

## Selected Projects

<div class="row">
    {% assign sorted_projects = site.projects | sort: "importance" %}
    {% for project in sorted_projects limit:3 %}
        {% include projects.liquid %}
    {% endfor %}
</div>

[View all projects](/projects/)
