---
title: "BAJA Frame Design and Manufacturing"
excerpt: "Designing the full frame for the UBC BAJA car and leading its in-house manufacturing"
collection: portfolio
order: 0
---

{% comment %}
To add a cover photo to the portfolio list, upload it to /images/ and end the excerpt above with:
<br/><img src='/images/FILENAME.png'>
{% endcomment %}

## Overview

As Chassis Lead for the UBC BAJA SAE team, I designed the full frame for our off-road car and lead its manufacturing. The year before, I [designed and made rear support tubes](/portfolio/portfolio-3/) for a frame that was built out of house. This time we are making the entire frame ourselves, so the design, the coping templates, and the bending and coping process all had to work together.

**My role**
- Designed the frame in SolidWorks
- Created the coping templates in CAD
- Developed the process for bending and coping the tubes
- Lead a chassis team of 6, including timelines and junior members' design projects

**Tools:** SolidWorks (weldments, Simulation), ANSYS, Excel, tube bender

## Frame Design

I modeled the frame members as SolidWorks weldments. Three things drove where the tubes went:

- **Rules:** I checked each revision against the BAJA SAE rulebook, including member lengths, bend limits, and Named Point placement, so that problems showed up in CAD and not during fabrication.
- **Packaging:** I worked around the suspension and powertrain, placing tubes to clear the control arms, fuel tank, and exhaust.
- **Manufacturing:** Every tube had to be something we could bend, cope, and fit in our own shop.

{% comment %} ADD: CAD image of the full frame. {% endcomment %}

## Analysis

I ran static and dynamic FEA on the frame and its mounting tabs in ANSYS and SolidWorks Simulation.

{% comment %} ADD: load cases, safety factor, what changed because of the results, and an FEA plot. {% endcomment %}

## From CAD to Cut Tubes

I generated the cut list from the SolidWorks model, then built a cutting plan and purchase order from it in Excel.

### Coping Templates

Each tube end has to be coped, or notched, to sit against the tube it joins. I made a template for this in CAD: the end of the tube is flattened into a 2D shape, printed at 1:1 scale, and wrapped around the real tube to mark the cut. A reference dimension on each sheet confirms that it printed at the right size.

I first worked out this method on the rear support tubes, shown below, and then used it for the full frame.

<figure>
  <img src="/images/surfaceFlatten.png" alt="SolidWorks model of a tube joint with the coped tube end flattened into a 2D template">
  <figcaption>Flattening a coped tube end into a template (rear support tubes, previous car)</figcaption>
</figure>

<figure>
  <img src="/images/templateEx.png" alt="Two printable coping templates marked top and bottom, with a 5.00 reference dimension above them">
  <figcaption>Printable templates with a reference dimension for checking scale (rear support tubes, previous car)</figcaption>
</figure>

### Bending and Coping Process

The rear support tubes were the first frame tubes our team made in-house. For the full frame, I set up a process for bending and coping every tube ourselves.

{% comment %} ADD: the bending steps, bender used, how bend angle and rotation were checked, how copes were cut, and shop photos. {% endcomment %}
