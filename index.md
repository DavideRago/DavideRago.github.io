---
layout: default
---

<nav class="topbar" aria-label="Main navigation">
  <a href="#about">About</a>
  <a href="#projects">Projects</a>
  <a href="#experience">Experience</a>
  <a href="#contact">Contact</a>
</nav>

<section id="about" class="page-section">
  <div class="about-content">
    <h2>About</h2>
      <p>{{ site.description }}</p>
      <p>Robotics Engineer with an MSc in Robotics Engineering from Aalborg University and two internships at ESA ESTEC. Working at the intersection of robotics, computer vision, and human–robot interaction, with experience in robotic systems development, 3D perception, teleoperation, and autonomous systems.</p>
      <div class="fun-fact">
        <h3>Fun fact</h3>
        <p>When I am not working on robotics, I make mugs!</p>
        <div class="mug-gallery">
          <figure><img src="{{ '/images/caterpillar mug.png' | relative_url }}" alt="Handmade caterpillar mug"></figure>
          <figure><img src="{{ '/images/dino mug.png' | relative_url }}" alt="Handmade dinosaur mug"></figure>
        </div>
      </div>
  </div>
</section>

<section id="projects" class="page-section">
  <h2>Projects</h2>
  <nav aria-label="Project list">
    <ol class="project-list">
      <li>
        <a class="project-row" href="{{ '/projects/vln.html' | relative_url }}">
          <img src="{{ '/images/VLN/environment.png' | relative_url }}" alt="Preview of the assistive home robotics simulation">
          <span>01</span>
          <strong>A Vision-Language Navigation System for Assistive Home Robotics</strong>
          <em>View project →</em>
        </a>
      </li>
      <li>
        <a class="project-row" href="{{ '/projects/neurosteadycontrol.html' | relative_url }}">
          <img src="{{ '/images/NEURO/experiment and data acq.jpeg' | relative_url }}" alt="Preview of the NeuroSteadyControl EEG setup">
          <span>02</span>
          <strong>NeuroSteadyControl: ROS-Based BCI for Robotic Arms Using SSVEP Signals</strong>
          <em>View project →</em>
        </a>
      </li>
      <li>
        <a class="project-row" href="{{ '/projects/reinforcement-learning.html' | relative_url }}">
          <span class="project-placeholder" aria-hidden="true"></span>
          <span>03</span>
          <strong>Reinforcement Learning for Robotics</strong>
          <em>View project →</em>
        </a>
      </li>
    </ol>
  </nav>
</section>

<section id="experience" class="page-section">
  <h2>Selected Experience</h2>
  <div class="experience-list">
    <article>
      <p class="project-number">EUROPEAN SPACE AGENCY · ESA ESTEC</p>
      <h3>Robotics Engineer Intern · Apr 2026 – Aug 2026</h3>
      <p>Developed a teleoperation system for a robotic mobile manipulator as part of my MSc thesis, combining haptic feedback, real-time control, and visual cues to support intuitive operation under communication delay.</p>
      <p>The system enables one operator to control both the robotic arm and mobile base together. I validated it through a user study comparing it with a conventional control approach, measuring usability, workload, and trust. The work was presented at the Joint i-SAIRAS &amp; iSpaRo Conference 2026 in Cologne.</p>
    </article>
    <article>
      <p class="project-number">EUROPEAN SPACE AGENCY · ESA ESTEC</p>
      <h3>Robotics Engineer Intern · Sep 2025 – Feb 2026</h3>
      <p>Worked in the Human-Robot Interaction Lab on robotic teleoperation for space applications. Designed and implemented vision-based monitoring systems, multimodal feedback for improved depth perception, and a virtual haptic simulation built from multiview point-cloud data.</p>
      <p>The work addressed latency, occlusion, and sensor limitations while strengthening my experience in robotics software development, perception, system integration, and human-in-the-loop research.</p>
    </article>
  </div>
</section>

<section id="contact" class="page-section">
  <h2>Contact</h2>
  <p><a href="mailto:daviderag2586@gmail.com">daviderag2586@gmail.com</a></p>
  <p><a href="tel:+4550350883">+45 50350883</a></p>
  <p><a href="https://www.linkedin.com/in/davide-ragogna/" target="_blank" rel="noopener noreferrer">LinkedIn</a></p>
</section>
