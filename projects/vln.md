---
layout: default
title: Vision-Language Navigation
---

<main class="project-page">
  <a class="back-link" href="{{ '/' | relative_url }}#projects">← Back to projects</a>
  <p class="project-number">01 · GROUP PROJECT</p>
  <h1>A Vision-Language Navigation System for Assistive Home Robotics</h1>
  <p class="project-lead">A collaborative project developing an assistive mobile robot system that understands natural-language commands and autonomously navigates home environments to support individuals with mobility impairments.</p>

  <ul class="project-details">
    <li>Integrated GPT-4o-mini to understand and interpret user commands.</li>
    <li>Used YOLO11-Seg to detect and identify objects in the environment.</li>
    <li>Implemented RTAB-Map for mapping and localization.</li>
    <li>Enabled autonomous navigation using ROS2 Nav2.</li>
    <li>Successfully demonstrated the system using the TIAGo robot in Gazebo simulation.</li>
  </ul>

  <div class="project-gallery">
    <figure>
      <img src="{{ '/images/VLN/environment.png' | relative_url }}" alt="Gazebo simulation environment for the vision-language navigation project">
      <figcaption>TIAGo robot navigating a simulated home environment in Gazebo.</figcaption>
    </figure>
  </div>

  <p class="project-tags">Group project · GPT-4o-mini · YOLO11-Seg · RTAB-Map · ROS2 Nav2 · TIAGo</p>
  <p class="project-links">
    <a href="https://ieeexplore.ieee.org/document/11163226" target="_blank" rel="noopener noreferrer">Publication ↗</a>
    <a href="https://github.com/mBoegh/A-Vision-Language-Framework-for-Assistive-Home-Robotics" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
  </p>
</main>
