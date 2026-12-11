---
layout: project
title: Wind Turbine Blade Design
description: Aerodynamic design and experimental testing of a small-scale wind turbine
technologies: [Aerodynamics, CAD, Fusion 360, Blade Element Momentum Theory, Wind Tunnel Testing, 3D Printing, Experimental Data Analysis]
image: /assets/images/Blade1.png
---
<div class="carousel">
  <div class="carousel-container">
    <div class="left"><img id="left-img" src="" /></div>
    <div class="center"><img id="center-img" src="" /></div>
    <div class="right"><img id="right-img" src="" /></div>
  </div>
  <button class="carousel-btn prev" onclick="prevSlide()">&#10094;</button>
  <button class="carousel-btn next" onclick="nextSlide()">&#10095;</button>
</div>

<div class="technologies">
  {% for tech in page.technologies %}
    <span class="tech-box">{{ tech }}</span>
  {% endfor %}
</div>

<script>
  const images = [
    '{{ site.baseurl }}/assets/images/Blade1.png',
    '{{ site.baseurl }}/assets/images/Blade2.png',
    '{{ site.baseurl }}/assets/images/Blade3.png',
    '{{ site.baseurl }}/assets/images/Blade4.png',
    '{{ site.baseurl }}/assets/images/Blade5.png'
  ];
  let currentIndex = 0;

  function updateCarousel() {
    const leftIndex = (currentIndex - 1 + images.length) % images.length;
    const rightIndex = (currentIndex + 1) % images.length;
    document.getElementById('left-img').src = images[leftIndex];
    document.getElementById('center-img').src = images[currentIndex];
    document.getElementById('right-img').src = images[rightIndex];
  }

  function nextSlide() {
    currentIndex = (currentIndex + 1) % images.length;
    updateCarousel();
  }

  function prevSlide() {
    currentIndex = (currentIndex - 1 + images.length) % images.length;
    updateCarousel();
  }

  // Initialize
  updateCarousel();
</script>

<div>
<p>
This project was conducted as part of MAE 4272: Fluids and Heat Transfer Laboratory at Cornell University. The objective was to design, manufacture, and experimentally test a small-scale wind turbine that maximizes mechanical power at a wind speed of 5 m/s while maintaining at least 60% of its power at neighboring wind speeds. Our design also had to satisfy geometric, structural, manufacturing, and experimental equipment constraints.
</p>
</div>

<div>
<p>
We designed a three-bladed rotor using a NACA 4412 airfoil with a varying chord and pitch distribution along the blade span. We used aerodynamic and structural models to guide our design choices, taking into account the variation in relative airflow velocity, angle of attack, and mechanical loading along the blade. The final geometry was developed in CAD and manufactured using 3D-printed Accura 25 resin.
</p>
</div>

<div>
<p>
We tested our rotor in a wind tunnel at four different wind speeds, varying the applied braking torque and measuring rotational speed and mechanical power. Our turbine achieved a maximum recorded power of 1.178 W at 5.16 m/s, with a power coefficient of 14.92%. At 4.50 m/s, it matched the highest-performing rotor from our previous laboratory experiments while operating at a lower rotational speed. Although we fell slightly short of our power retention target in the measured comparison, the results provided valuable insight into the limitations of our design and potential improvements.
</p>
</div>

<div>
<p>
During this project, my work focused on the aerodynamic design of the blade and the development of its CAD geometry, particularly the selection of chord and pitch distributions along the blade span, as well as on the experimental testing of the blade, the analysis and presentation of the results. This project allowed me to connect theoretical aerodynamic models with manufacturing constraints and experimental performance. This work was conducted in collaboration with Aarian Mepani and Bridget McAvoy, Cornell Mechanical Engineering students.
</p>
</div>