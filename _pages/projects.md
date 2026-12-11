---
permalink: /projects/
title: "Projects"
author_profile: true
---

<p>This page highlights selected work in robotics, automotive engineering, mechanical design, CAD, simulation, and computer vision.</p>

<hr>


<a id="go2-quadruped-robotics"></a>
<a id="go1-quadruped-robotics"></a>

<h2>Gesture-Based Safe Navigation and Human-Robot Interaction for a Quadruped Robot</h2>

<div class="project-tags project-tags-detail">
Unitree Go2 • Python • MediaPipe • Computer Vision • Human-Robot Interaction • Dashboard Development • Robot Control
</div>

<img class="project-detail-image"
src="/assets/images/go2/go2-research-poster.png"
alt="Gesture-Based Safe Navigation and Human-Robot Interaction research poster">


<h3>Overview</h3>

<p>Hazardous and remote environments can make direct inspection difficult or unsafe for human operators. This research investigates how gesture-based human-robot interaction can provide an intuitive method for controlling a Unitree Go2 quadruped during remote inspection and navigation tasks.</p>

<p>A webcam captures the operator's hand gestures, MediaPipe extracts hand landmarks, and a gesture classifier converts those landmarks into validated robot commands. The system integrates local simulation, a custom web dashboard, safety-aware command logic, and physical Go2 control.</p>


<h3>System Architecture</h3>

<p>The gesture-to-robot pipeline connects perception, command classification, safety logic, and multiple robot interfaces.</p>

<ul>
<li>Webcam captures the operator's hand movements</li>
<li>MediaPipe identifies real-time hand landmarks</li>
<li>A gesture classifier recognizes the intended command</li>
<li>Command logic filters and validates the gesture</li>
<li>Validated commands are sent to the local motion map, web dashboard, or physical Unitree Go2</li>
</ul>


<h3>Gesture Vocabulary</h3>

<p>The system uses an eight-command gesture vocabulary designed for intuitive operation and reliable recognition:</p>

<div class="skill-list">
<span class="skill-tag">Stop</span>
<span class="skill-tag">Forward</span>
<span class="skill-tag">Backward</span>
<span class="skill-tag">Left</span>
<span class="skill-tag">Right</span>
<span class="skill-tag">Speed Up</span>
<span class="skill-tag">Speed Down</span>
<span class="skill-tag">Jump</span>
</div>

<p>Gestures were tuned to improve recognition reliability while reducing unintended commands during operation.</p>


<h3>Safety and Control Logic</h3>

<ul>
<li>Stop the robot when no valid gesture is detected</li>
<li>Keep robot speed within defined limits</li>
<li>Continuously filter gesture inputs before issuing commands</li>
<li>Use cooldown logic to prevent repeated jump commands</li>
<li>Test commands in simulation before physical operation</li>
<li>Allow gesture control to be enabled or disabled through the dashboard</li>
</ul>


<h3>Local Simulation and Motion Map</h3>

<p>Before physical implementation, gesture commands can be evaluated through a local simulation and motion-map interface. This provides immediate visual feedback about the recognized gesture, active command, robot position, and motion response.</p>


<h3>Dashboard and Robot Interface</h3>

<p>A custom web dashboard serves as a centralized interface for monitoring and operating the robotics system. It brings together robot feedback, gesture recognition, camera information, sensor visualization, and control functions in a single interface.</p>

<p>The dashboard also provides the operator with direct feedback about recognized gestures and robot behavior, helping create a closed-loop human-robot control system.</p>


<h3>Physical Implementation</h3>

<p>The gesture-control framework was extended from simulation to the physical Unitree Go2. Using hand gesture commands, the operator directed the robot toward a pressure gauge for visual inspection.</p>

<p>This demonstration shows the system's potential for remote monitoring and inspection in industrial or hazardous environments while reducing the need to place personnel directly in potentially dangerous areas.</p>


<h3>Physical Robot Demo</h3>

<video class="project-video" controls preload="metadata">
<source src="/assets/files/go2/go2-physical-demo-web.mp4" type="video/mp4">
Your browser does not support embedded video.
</video>


<h3>Research Team</h3>

<img class="project-detail-image"
src="/assets/images/go2/go2-team.jpg"
alt="Quadruped robotics research team with Unitree Go2 and research poster">

<p><strong>Researchers:</strong> Camden Norris, John Mower, and Ethan Wilkinson</p>

<p><strong>Project Lead:</strong> Dr. Sriram Krishnamoorthy</p>

<p><strong>Advisor:</strong> Dr. Umesh Vaidya</p>


<h3>Results</h3>

<p>The gesture-based control system demonstrated reliable gesture recognition and responsive robot motion across simulation, dashboard, and physical robot testing. The project demonstrated a closed-loop control framework in which operator gestures are translated into validated commands while the interface provides continuous feedback about system behavior.</p>


<h3>Future Work</h3>

<ul>
<li>Autonomous mapping using SLAM</li>
<li>Improved gesture recognition under varying lighting and environmental conditions</li>
<li>Greater robustness during real-world inspection tasks</li>
<li>Autonomous assistance for goal-reaching and inspection</li>
<li>Expanded perception and navigation capabilities</li>
</ul>


<h3>Technical Focus</h3>

<div class="skill-list">
<span class="skill-tag">Unitree Go2</span>
<span class="skill-tag">Python</span>
<span class="skill-tag">MediaPipe</span>
<span class="skill-tag">Computer Vision</span>
<span class="skill-tag">Hand Tracking</span>
<span class="skill-tag">Gesture Recognition</span>
<span class="skill-tag">Human-Robot Interaction</span>
<span class="skill-tag">Web Dashboard</span>
<span class="skill-tag">Simulation</span>
<span class="skill-tag">Robot Control</span>
<span class="skill-tag">Safety Logic</span>
<span class="skill-tag">Git</span>
<span class="skill-tag">GitHub</span>
</div>


<hr>


<a id="mechanical-hand-mixer"></a>

<h2>Mechanical Hand Mixer Design</h2>

<div class="project-tags project-tags-detail">
SolidWorks • CAD • Mechanical Design • Simulation
</div>

<img class="project-detail-image mixer-project-image"
src="/assets/images/hand-mixer/complete-assembly.jpg"
alt="SolidWorks mechanical hand mixer assembly">


<h3>Overview</h3>

<p>Designed and assembled a multi-component mechanical hand mixer in SolidWorks. The project combined individual component modeling, mechanical assembly design, engineering drawings, material selection, motion, and structural analysis.</p>


<h3>Project Highlights</h3>

<ul>
<li>Modeled individual mechanical components in SolidWorks</li>
<li>Created the complete mechanical assembly</li>
<li>Developed the crank and gear mechanism</li>
<li>Produced dimensioned engineering drawings</li>
<li>Selected materials for individual components</li>
<li>Evaluated von Mises stress</li>
<li>Evaluated displacement</li>
<li>Created a mechanical motion demonstration</li>
</ul>


<h3>Assembly Demo</h3>

<video class="project-video" controls preload="metadata">
<source src="/assets/files/hand-mixer/complete-assembly.mp4" type="video/mp4">
Your browser does not support embedded video.
</video>


<h3>Engineering Analysis</h3>

<div class="analysis-grid">

<div class="analysis-item">
<img src="/assets/images/hand-mixer/stress-plot.jpg"
alt="SolidWorks von Mises stress analysis">
<p><strong>Von Mises Stress Analysis</strong></p>
</div>

<div class="analysis-item">
<img src="/assets/images/hand-mixer/displacement-plot.jpg"
alt="SolidWorks displacement analysis">
<p><strong>Displacement Analysis</strong></p>
</div>

</div>


<h3>Technical Drawings</h3>

<div class="portfolio-buttons">

<a class="portfolio-button primary"
href="/assets/files/hand-mixer/complete-assembly.pdf"
target="_blank">
Assembly Drawing
</a>

<a class="portfolio-button"
href="/assets/files/hand-mixer/beater-base.pdf"
target="_blank">
Beater Base Drawing
</a>

<a class="portfolio-button"
href="/assets/files/hand-mixer/crank.pdf"
target="_blank">
Crank Drawing
</a>

</div>


<hr>


<a id="clemson-formula-sae"></a>

<h2>Clemson Formula SAE</h2>

<div class="project-tags project-tags-detail">
Automotive Engineering • Powertrain • Mechanical Design • Vehicle Development
</div>


<h3>Overview</h3>

<p>I am a member of Clemson Formula SAE's Powertrain Division, where I have the opportunity to apply automotive engineering concepts to the development of a competition vehicle.</p>

<p>The experience provides hands-on exposure to the engineering design process while working within a multidisciplinary student team.</p>


<h3>Areas of Experience</h3>

<ul>
<li>Automotive powertrain systems</li>
<li>Mechanical design</li>
<li>Vehicle development</li>
<li>Engineering collaboration</li>
<li>Design evaluation</li>
<li>Team-based problem solving</li>
<li>Applying classroom engineering concepts to a real vehicle platform</li>
</ul>


<h3>Technical Focus</h3>

<div class="skill-list">
<span class="skill-tag">Automotive Engineering</span>
<span class="skill-tag">Powertrain</span>
<span class="skill-tag">Mechanical Design</span>
<span class="skill-tag">Vehicle Development</span>
<span class="skill-tag">Engineering Collaboration</span>
</div>
