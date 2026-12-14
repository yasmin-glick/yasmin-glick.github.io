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

<div style="clear: both; padding-top: 30px;"></div>

<h2>Selected Projects</h2>

<style>
.home-project-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 20px;
    margin: 20px 0;
}
.home-project-card {
    display: block;
    border: 1px solid var(--global-divider-color, #555);
    border-radius: 8px;
    overflow: hidden;
    color: var(--global-text-color) !important;
    text-decoration: none !important;
}
.home-project-card img {
    width: 100%;
    height: 160px;
    object-fit: cover;
    display: block;
}
.home-project-card .project-info {
    padding: 15px;
}
.home-project-card:hover {
    transform: translateY(-3px);
    transition: transform 0.2s ease;
}
@media (max-width: 600px) {
    .home-project-grid {
        grid-template-columns: 1fr;
    }
}
</style>

<div class="home-project-grid">
    {% assign sorted_projects = site.projects | sort: "importance" %}
    {% for project in sorted_projects limit:3 %}
    <a class="home-project-card" href="{{ project.url | relative_url }}">
        <img src="{{ project.img | relative_url }}" alt="{{ project.title }}">
        <div class="project-info">
            <h3>{{ project.title }}</h3>
            <p>{{ project.description }}</p>
        </div>
    </a>
    {% endfor %}
</div>

<a href="/projects/">View all projects</a>
