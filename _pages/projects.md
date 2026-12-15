---
permalink: /projects/
title: "Projects"
author_profile: true
---

<p>This page highlights selected work in robotics, software development, automotive engineering, mechanical design, CAD, simulation, and computer vision.</p>

<hr>

<a id="go2-quadruped-robotics"></a>
<a id="go1-quadruped-robotics"></a>
<h2>Gesture-Based Safe Navigation and Human-Robot Interaction for a Quadruped Robot</h2>
<div class="project-tags project-tags-detail">
Unitree Go2 • Python • MediaPipe • Computer Vision • Human-Robot Interaction • Dashboard Development • Robot Control
</div>
<img class="project-detail-image" src="/assets/images/go2/go2-research-poster.png" alt="Gesture-Based Safe Navigation and Human-Robot Interaction research poster">

<h3>Research Overview</h3>
<p>Hazardous and remote environments can make direct inspection difficult or unsafe for human operators. This research investigates how gesture-based human-robot interaction can provide an intuitive method for controlling a Unitree Go2 quadruped during remote inspection and navigation tasks.</p>
<p>A webcam captures the operator's hand gestures, MediaPipe extracts hand landmarks, and a gesture classifier converts those landmarks into validated robot commands. The system integrates local simulation, a custom web dashboard, safety-aware command logic, and physical Go2 control.</p>

<h3>System Architecture</h3>
<p>The gesture-to-robot pipeline connects computer vision, command classification, safety logic, and physical robot operation.</p>
<ul>
<li>Webcam captures the operator's hand movements</li>
<li>MediaPipe identifies real-time hand landmarks</li>
<li>A gesture classifier recognizes the intended command</li>
<li>Command logic filters and validates gesture inputs</li>
<li>Validated commands are sent to the local motion map, web dashboard, or physical Unitree Go2</li>
</ul>

<h3>Gesture Vocabulary</h3>
<p>The system uses an eight-command gesture vocabulary designed for intuitive operation and reliable recognition.</p>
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
<li>Automatically stop the robot when no valid gesture is detected</li>
<li>Maintain robot speed within defined limits</li>
<li>Continuously filter gesture inputs before issuing commands</li>
<li>Implement cooldown logic to prevent repeated jump commands</li>
<li>Evaluate commands in simulation before physical operation</li>
<li>Enable or disable gesture control through the dashboard</li>
</ul>

<h3>Local Simulation and Motion Map</h3>
<p>Before physical implementation, gesture commands can be evaluated through a local simulation and motion-map interface. This provides immediate visual feedback about the recognized gesture, active command, estimated robot position, and motion response.</p>
<p>The simulation environment supports gesture testing and refinement before commands are transmitted to the physical robot.</p>

<h3>Dashboard and Robot Interface</h3>
<p>A custom web dashboard was developed to serve as a centralized interface for monitoring and operating the robotics system. The dashboard integrates robot feedback, gesture recognition, camera information, environmental perception, and control functions into a single interface.</p>
<ul>
<li>Real-time gesture recognition and command feedback</li>
<li>Robot status and battery monitoring</li>
<li>Camera and environmental visualization</li>
<li>Gesture control activation and deactivation</li>
<li>Robot movement and speed feedback</li>
<li>Safety monitoring and operator override</li>
</ul>
<p>The dashboard provides continuous feedback between the operator and the robot, supporting a closed-loop human-robot control framework.</p>

<h3>Physical Implementation</h3>
<p>The gesture-control framework was extended from simulation to the physical Unitree Go2. Using hand gesture commands and dashboard feedback, the operator navigated the robot through a simulated industrial environment toward a pressure gauge for visual inspection.</p>
<p>This demonstration highlights the potential for remote monitoring and inspection in hazardous or difficult-to-access environments while reducing the need to expose personnel to potentially dangerous conditions.</p>

<h3>Physical Robot Demo</h3>
<p>This video showcases the physical implementation of our gesture-based quadruped control system, demonstrating the integration of computer vision, gesture recognition, dashboard feedback, and robot operation.</p>
<video class="project-video" controls playsinline preload="metadata" style="width:100%; max-width:400px; max-height:600px; height:auto; object-fit:contain; display:block; margin:20px auto;">
<source src="/assets/images/go2/go2-physical-demo-web.mp4" type="video/mp4">
Your browser does not support embedded video.
</video>
<div class="portfolio-buttons">
<a class="portfolio-button" href="/assets/images/go2/go2-physical-demo-web.mp4" target="_blank" rel="noopener noreferrer">Open Full Video</a>
</div>

<h3>Research Team</h3>
<img class="project-detail-image" src="/assets/images/go2/go2-team.jpg" alt="DyCo AI research team with Unitree Go2 and research poster" style="max-width:750px; height:auto; max-height:none; object-fit:contain; margin-left:auto; margin-right:auto;">
<div class="experience-card">
<h3>Dynamics, Control, Autonomy and Intelligence Lab</h3>
<div class="experience-meta">Clemson University • DyCo AI Lab</div>
<p><strong>Researchers:</strong> Camden Norris, John Mower, and Ethan Wilkinson</p>
<p><strong>Project Lead:</strong> Dr. Sriram Krishnamoorthy</p>
<p><strong>Advisor:</strong> Dr. Umesh Vaidya</p>
</div>

<h3>Research Results</h3>
<p>The gesture-based control system demonstrated reliable gesture recognition and responsive robot motion during simulation and physical robot testing. The team demonstrated a closed-loop control framework by navigating a maze and visually inspecting a pressure gauge in a simulated nuclear power plant environment.</p>
<p>The project demonstrates how natural human gestures can be combined with robotic perception and real-time feedback to support remote inspection tasks.</p>

<h3>Future Work</h3>
<ul>
<li>Autonomous environmental mapping using SLAM</li>
<li>Improved gesture recognition under varying lighting conditions</li>
<li>Greater robustness across different operating environments</li>
<li>Autonomous assistance for goal-reaching and inspection tasks</li>
<li>Expanded environmental perception and navigation capabilities</li>
</ul>

<h3>Research Poster</h3>
<p>View the complete research poster for additional information about the system architecture, gesture vocabulary, dashboard, safety logic, and physical implementation.</p>
<div class="portfolio-buttons">
<a class="portfolio-button primary" href="/assets/images/go2/go2-research-poster.png" target="_blank" rel="noopener noreferrer">View Full Research Poster</a>
<a class="portfolio-button" href="/assets/images/go2/go2-research-poster.png" download>Download Poster</a>
</div>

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
<span class="skill-tag">Environmental Perception</span>
<span class="skill-tag">Git</span>
<span class="skill-tag">GitHub</span>
</div>

<hr>

<a id="statpro-golf-dashboard"></a>
<h2>StatPro | Real-Time Golf Analytics</h2>
<div class="project-tags project-tags-detail">Python • Computer Vision • Data Analytics • GSPro • FlightScope Mevo Plus</div>
<div class="experience-meta">Solo Personal Interest Project • Independently Developed by Camden Norris • In Development</div>

<h3>Project Overview</h3>
<p>StatPro is a solo personal interest project that I conceived and am independently developing to combine my interests in golf, engineering, computer vision, and software development. I am building the application around a GSPro golf simulator and FlightScope Mevo Plus launch monitor to turn simulator data into a more personalized, interactive, and competitive experience.</p>
<p>My goal is to go beyond displaying statistics from a single shot or round. StatPro is designed to build an individualized performance profile for each golfer over time, allowing players to compare past and current results, recognize improvements, set personal goals, and compete with friends. Live feedback, personal records, achievements, and leaderboards make that progress more visible and rewarding.</p>

<h3>Long-Term Performance and Individualized Player Profiles</h3>
<p>The long-term vision for StatPro is to develop a persistent performance history for each golfer across practice sessions and completed rounds. By associating shot and round data with an individual profile, the system is designed to help players understand their strengths, identify areas for improvement, and evaluate their progress over time rather than focusing only on their most recent performance.</p>
<ul>
<li>Individual player profiles with historical shot and round statistics</li>
<li>Performance comparisons across sessions, including distance, ball speed, and consistency</li>
<li>Long-term trends in scoring, fairways hit, greens in regulation, and putting</li>
<li>Personal bests, milestones, and achievements that reward improvement</li>
<li>Friendly competition through leaderboards and individual performance comparisons</li>
</ul>
<p>The objective is to make the simulator experience more fun and competitive for golfers of different skill levels while providing meaningful feedback that supports individual improvement. Persistent history and more detailed trend analysis remain areas of ongoing development and testing.</p>

<h3>Live Dashboard</h3>
<p>The current on-course display presents the identified golfer, score relative to par, shot metrics, and round statistics in a large-format interface designed to be readable from the hitting area.</p>
<img class="project-detail-image" src="/assets/images/statpro/statpro-dashboard.jpg" alt="StatPro on-course dashboard showing player identity, ball speed, carry, total distance, backspin, launch angle and round statistics on a television" loading="lazy" style="width:100%; max-width:540px; height:auto; max-height:none; object-fit:contain; display:block; margin:20px auto;">
<div class="analysis-grid">
<div class="analysis-item">
<h3>Shot Metrics</h3>
<ul>
<li>Ball speed</li>
<li>Carry and total distance</li>
<li>Backspin and launch angle</li>
<li>Shot finish and lie</li>
</ul>
</div>
<div class="analysis-item">
<h3>Round Metrics</h3>
<ul>
<li>Score relative to par and holes played</li>
<li>Fairways in regulation (FIR)</li>
<li>Greens in regulation (GIR)</li>
<li>Putts and mulligans</li>
</ul>
</div>
</div>

<h3>Live Leaderboard and Personal Records</h3>
<p>StatPro includes a leaderboard view for comparing golfers during a round. The interface displays player rankings, scores, holes completed, and FIR and GIR percentages. Personal record notifications highlight individual milestones while the round is in progress.</p>
<img class="project-detail-image" src="/assets/images/statpro/statpro-leaderboard.jpg" alt="StatPro live leaderboard showing two golfers, scores, holes completed, fairway and green percentages, and a personal record notification" loading="lazy" style="width:100%; max-width:540px; height:auto; max-height:none; object-fit:contain; display:block; margin:20px auto;">

<h3>Player Identification</h3>
<p>A key development objective is to use camera-based player recognition to associate shot data with the correct golfer. The player display shows the identified golfer and their profile image. Ongoing testing focuses on reliable automatic recognition and correct player attribution as golfers alternate shots.</p>

<h3>System Integration and Development</h3>
<p>I am responsible for the project from initial concept through software development, interface design, system integration, and testing. I chose a passive, read-only monitoring approach to minimize interference with the existing GSPro and launch monitor connection. Development involves identifying usable simulator data, processing it, linking it to the active golfer, and organizing individual shot and round metrics for both immediate feedback and long-term performance analysis.</p>
<p>Building StatPro independently gives me practical experience in Python programming, computer vision, data processing, user interface design, and integration with existing hardware and software. The project also requires debugging, testing data accuracy, and refining the interface based on real simulator use.</p>
<div class="experience-card">
<h3>Development Workflow</h3>
<p>Simulator and launch monitor data → data monitoring and processing → player attribution → individual shot and round statistics → live dashboard and leaderboard → long-term player history (in development).</p>
</div>

<h3>Current Progress</h3>
<p>The application has been demonstrated on a dedicated television in a physical golf simulator setup. The dashboard and leaderboard show player-specific shot values, round standings, and personal record notifications. Further testing is focused on the accuracy and reliability of automatic player identification, shot attribution, and statistics throughout complete rounds.</p>
<!-- StatPro demo video can be added here when the recording is available. -->

<h3>Future Development</h3>
<ul>
<li>Improve automatic player recognition and shot attribution</li>
<li>Refine practice range and on-course mode detection</li>
<li>Develop and validate persistent player profiles, historical comparisons, and lifetime performance trends</li>
<li>Expand achievements, personal records, and competitive performance comparisons</li>
<li>Validate round statistics and data handling across additional simulator sessions</li>
</ul>

<h3>Technical Focus</h3>
<div class="skill-list">
<span class="skill-tag">Python</span>
<span class="skill-tag">Computer Vision</span>
<span class="skill-tag">Player Recognition</span>
<span class="skill-tag">Data Analytics</span>
<span class="skill-tag">Real-Time Dashboards</span>
<span class="skill-tag">Data Visualization</span>
<span class="skill-tag">Software Development</span>
<span class="skill-tag">GSPro</span>
<span class="skill-tag">FlightScope Mevo Plus</span>
<span class="skill-tag">System Integration</span>
</div>

<hr>

<a id="mechanical-hand-mixer"></a>
<h2>Mechanical Hand Mixer Design</h2>
<div class="project-tags project-tags-detail">SolidWorks • CAD • Mechanical Design • Simulation</div>
<img class="project-detail-image mixer-project-image" src="/assets/images/hand-mixer/complete-assembly.jpg" alt="SolidWorks mechanical hand mixer assembly">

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
<video class="project-video" controls playsinline preload="metadata">
<source src="/assets/files/hand-mixer/complete-assembly.mp4" type="video/mp4">
Your browser does not support embedded video.
</video>

<h3>Engineering Analysis</h3>
<div class="analysis-grid">
<div class="analysis-item">
<img src="/assets/images/hand-mixer/stress-plot.jpg" alt="SolidWorks von Mises stress analysis">
<p><strong>Von Mises Stress Analysis</strong></p>
</div>
<div class="analysis-item">
<img src="/assets/images/hand-mixer/displacement-plot.jpg" alt="SolidWorks displacement analysis">
<p><strong>Displacement Analysis</strong></p>
</div>
</div>

<h3>Technical Drawings</h3>
<div class="portfolio-buttons">
<a class="portfolio-button primary" href="/assets/files/hand-mixer/complete-assembly.pdf" target="_blank">Assembly Drawing</a>
<a class="portfolio-button" href="/assets/files/hand-mixer/beater-base.pdf" target="_blank">Beater Base Drawing</a>
<a class="portfolio-button" href="/assets/files/hand-mixer/crank.pdf" target="_blank">Crank Drawing</a>
</div>

<hr>

<a id="clemson-formula-sae"></a>
<h2>Clemson Formula SAE</h2>
<div class="project-tags project-tags-detail">Automotive Engineering • Powertrain • Mechanical Design • Vehicle Development</div>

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
