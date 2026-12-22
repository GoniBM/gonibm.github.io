---
title: "Autonomous Robot"
excerpt: "An autonomous robot built to find and rescue stuffed pets in a robotics competition."
collection: portfolio
order: 3
teaser: robot-1.jpg
tools: [Onshape, C++, ESP32]
---

## Overview

This project involved designing and building an autonomous robot to save pets from a burning building. The scenario was an 8-square-foot surface with a ramp, debris, and other obstacles, with stuffed animals scattered throughout that needed to be brought to safety.

Each team programmed its robot to navigate the course, identify the pets, and carry them to the safe area.

<div class="figure-row">
{% include figure.html src="surface-assembly-2025.jpg" caption="Competition surface" %}
{% include figure.html src="maptop.jpg" caption="Course map from above" %}
</div>

There were three ways to approach the competition: drive the pets back and forth in a basket, collect them in a basket and zipline to safety at the end, or throw them through the hoop. Out of 15 teams, only our team and one other tried throwing. It was the hardest option, but we thought it would be a fun challenge.

**My main contributions**
- The chassis, the pet pickup claw, and the structural base for the throwing arm
- Designing and soldering the line-following circuit, mounting the IR sensors, and tuning the line-following PID
- Helping develop the state machine

**Technologies used**
- **Hardware:** ESP32, time-of-flight sensors, ultrasonic sensors, IR sensors, servo motors, DC motors
- **Software:** C++
- **Tools:** Onshape, 3D printer, soldering station, waterjet cutter, laser cutter, lathe, drill press

## Claw Design

The claw is driven by a servo motor through a gear reduction to increase torque, because picking up pets reliably mattered more than picking them up quickly. All of its parts are 3D printed and modular, so I could swap gear ratios and pincer designs without reprinting everything. This was especially useful because one pet was hidden inside a hollow pillar, and it took some fine tuning to handle every pickup on the map.

<div class="figure-row">
{% include figure.html src="claw.jpg" caption="Claw CAD" %}
{% include figure.html src="claw-image.jpg" caption="Finished claw on the robot" %}
</div>

<video controls preload="metadata">
  <source src="/images/Claw_Actuation.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Chassis Design

I designed the chassis from laser-cut hardboard using the tab and slot feature in Onshape. The pieces connect a bit like LEGO and are held together with wood glue. I chose this approach because it is quick to iterate on, which was essential given the tight timeline.

### Version 1

My first prototype was a simple box. It helped me gauge the laser cutter's tolerances, test the strength of the hardboard, give the team a visual reference for component placement, and try out wheel mounting.

### Version 2

This version turned our initial brainstorming into a chassis layout, with the general locations of the pickup arm and the throwing arm. It helped us visualize our constraints and do some early calculations.

<div class="figure-row">
{% include figure.html src="chassis-v1.jpg" caption="Version 1: box prototype" %}
{% include figure.html src="chassis-v2.jpg" caption="Version 2: early layout" %}
</div>

### Final Version

Going from a box to a full chassis meant making many layout decisions at once:

- **Electronics:** More robust components, like the wheel drivers and power board, went in the back. The sensitive control and sensing boards went up front, away from motor noise.
- **Traction:** We biased the centre of mass toward the rear so the driven wheels would have more grip.
- **Handoff:** The pickup arm had to pass pets cleanly to the throwing arm, with enough clearance for everything to move freely.
- **Strength:** The structure had to handle the force of the throwing arm without it ripping out of the chassis.

{% include figure.html src="chassis-top.jpg" caption="Final chassis from above" %}

## Drivetrain

Rear-wheel drive with a front caster is easy to maneuver, but a caster gets stuck on the 1-inch debris on the track. Four-wheel drive is faster, but it needs four motors, which adds weight and electrical noise near sensitive circuits. I chose rear-wheel drive with two front omni wheels, which gave us good maneuverability without extra motors and didn't get stuck the way a caster would.

I then calculated the ground clearance needed to drive up the ramp without bottoming out, and ran motor calculations to decide which drive motors to source. Those first calculations were unloaded. The robot ended up heavier than expected, so we iterated and switched to higher-torque motors.

<div class="figure-row">
{% include figure.html src="wheelcalc.jpg" caption="Ground clearance calculation" %}
{% include figure.html src="motorcalc.jpg" caption="Motor calculation" %}
</div>

I designed a custom 3D-printed motor mount so I could set the ground clearance precisely, along with pillow block mounts to rigidly hold the front omni wheel shafts. The omni wheels turned on a bearing at the far end of the shaft and were held axially with a shaft collar.

<div class="figure-row">
{% include figure.html src="motaa.jpg" caption="Motor mount" %}
{% include figure.html src="pillow.jpg" caption="Pillow block mount" %}
</div>

## Throwing Arm Base

The throwing arm needed its own support structure. To avoid shifting the centre of gravity too far back, I designed a lightweight base from two laser-cut acrylic triangles joined by two waterjet-cut sheet metal pieces. One piece forms the resting surface for the arm, and the other bolts the assembly to the chassis.

{% include figure.html src="ramp.jpg" caption="Throwing arm base" %}

## Results

The claw picked up pets reliably without dropping them. Where we struggled was dropping the pet cleanly into the throwing arm, and getting the arm to consistently reach pets that were farther from the target. We also mounted the throwing arm off to one side, which shifted our centre of mass more than we expected and made our line following inconsistent at times.

We didn't place first, but I don't regret going for the harder approach. It pushed us to solve problems we wouldn't have faced otherwise, and I came away with a lot more than I would have playing it safe.
