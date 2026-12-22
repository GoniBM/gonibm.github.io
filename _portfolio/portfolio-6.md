---
title: "Baja Frame Design and Manufacturing"
excerpt: "Designing the full frame for the UBC Baja car and leading its manufacturing, from CAD to coped, weld-ready tubes."
collection: portfolio
order: 1
teaser: frame-cad.jpg
teaser_fit: contain
tools: [SolidWorks, ANSYS, Tube coping]
---

## Overview

As Chassis Lead for the UBC Baja SAE team, I designed the full frame for our off-road car and lead its manufacturing.

- Designed the frame in SolidWorks
- Developed a CAD process for full-scale coping and bending templates
- Set up the shop process for coping tubes and preparing them for welding
- Lead a chassis team of six, including timelines and junior members' design projects

{% include figure.html src="frame-cad.jpg" caption="Frame model in SolidWorks" %}

## Frame Design

I modeled the frame members as SolidWorks weldments. Two things drove where the tubes went:

- **Rules:** I checked each revision against the Baja SAE rulebook, including member lengths, bend limits, and Named Point placement.
- **Packaging:** I placed tubes to clear the control arms, fuel tank, and exhaust, working around the suspension and powertrain.

The frame uses two tube sizes: 1.25 in. diameter with a 0.065 in. wall for primary members, and 1 in. diameter with a 0.049 in. wall for secondary members.

## Analysis

I ran static and dynamic FEA on the frame and its mounting tabs in ANSYS and SolidWorks Simulation.

{% comment %} ADD: load cases, safety factor, what changed because of the results, and an FEA plot. {% endcomment %}

## Coping Templates

Where two tubes meet, the end of one has to be coped, or notched, to fit against the other. For [last year's rear tubes](/portfolio/portfolio-3/) I worked out a first version of a paper template. For the full frame I developed a more advanced method and documented it step by step.

### Correcting the cope

SolidWorks weldments cut copes that taper to zero wall thickness at the edge. That edge is impractical to cut and poor for welding. I rebuild each tube end from its surfaces so the cope keeps its full wall thickness all the way around.

<div class="figure-row">
{% include figure.html src="cope-tapered.jpg" caption="Default cope, tapering to a thin edge" %}
{% include figure.html src="cope-full-wall.jpg" caption="Corrected cope with full wall thickness" %}
</div>

Before making a template, I check the joint in the assembly. The inside edge of the cope should touch the mating tube around its whole circumference.

{% include figure.html src="cope-contact-check.jpg" caption="Checking contact at the joint" %}

### Flattening the tube

I cut a very thin slit along the tube, convert it to sheet metal, and unroll it into a flat pattern. A K-factor of 1 keeps the pattern at the tube's outside circumference, so the printed paper wraps around it exactly.

The pattern goes onto a 1:1 drawing with a template for each end of the tube, plus:

- A centerline that keeps the two copes aligned with each other
- A base-to-base measurement that sets the distance between the templates
- Reference dimensions to confirm it printed at full scale
- Labels for the tube, its orientation, and what each end connects to

I mirror the drawing to make the template for the matching tube on the other side of the car.

<div class="figure-row">
{% include figure.html src="cope-flat-pattern.jpg" caption="Tube unrolled into a flat pattern" %}
{% include figure.html src="cope-drawing.jpg" caption="Template drawing, dimensions in inches" %}
</div>

### Bent tubes

Bent tubes also get a 1:1 bending template. It shows the bend angle, the tangent lines, and the point where they intersect, which makes it easier to mark the bend on the tube.

{% include figure.html src="bend-template.jpg" caption="Bending template with a 160° angle between the straight legs" %}

## Coping the Tubes

I generated the cut list from the SolidWorks model, then built the cutting plan and purchase order from it. Each tube is then coped by hand:

1. **Wrap** the printed templates around the tube.
2. **Measure** from template to template to set the length between copes.
3. **Rough cut** the shape with a cutoff disc on an angle grinder.
4. **Grind** closer to the line with a flap disc.
5. **Finish** to the line with a die grinder and a hand file.

{% include figure.html src="cope-template-wrapped.jpg" caption="Coped tube fitted against its mating tube, template still on" %}

## Weld Preparation

Good welds start with the fit. A cope that keeps its full wall thickness and sits tight against the mating tube gives the welder a consistent joint with no thin edges to burn through. Once a cope fits, I clean the tube with Scotch-Brite so the weld area is bare, clean metal.

The tubes are then held in position on a fixture table for welding. That work has its own page: [Baja Frame Jigging](/portfolio/portfolio-7/).

{% include figure.html src="frame-welding.jpg" caption="Welding the frame on the fixture table" %}
