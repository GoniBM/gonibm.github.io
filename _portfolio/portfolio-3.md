---
title: "Baja Frame Tubes"
excerpt: "Four rear frame tubes, designed, coped, and fitted by hand for the UBC Baja car."
collection: portfolio
order: 5
teaser: nicecope.jpg
tools: [SolidWorks, Tube coping, Hand fitting]
---

## Overview

I designed and made four rear frame tubes for the UBC Baja SAE car. The main frame was built out of house, but it needed extra tubes to comply with the rules. We added them in-house, which our team had not done before.

## Design

I started from the Baja SAE rules and what we could realistically manufacture, and built a 3D sketch of the tube geometry. From there I generated weldments and trimmed the members so the copes would mate cleanly.

<div class="figure-row">
{% include figure.html src="reartubessketch.jpg" caption="3D sketch" %}
{% include figure.html src="reartubesweldments.jpg" caption="New tubes as weldments" %}
</div>

{% include figure.html src="rear.jpg" caption="Trimmed rear tubes" %}

## Coping Templates

The welders specified that the inside surface of the coped tube must touch the outside of the mating tube. To achieve this, I:

1. Offset the inner intersection surface outward by the wall thickness, which defines the material to remove.
2. Added a slit along the outside of the tube, perpendicular to its axis.
3. Flattened the surface to get a 2D cut template.

<div class="figure-row">
{% include figure.html src="surfaceofftrim.jpg" caption="Offset and trimmed surface" %}
{% include figure.html src="surfaceflatten.jpg" caption="Flattened template" %}
</div>

I printed the templates at 1:1. Each drawing includes a reference dimension to verify the scale, and I adjusted the SolidWorks print ratio until the output matched. The slit is marked on each template as a top or bottom reference line. This keeps the copes on both ends of a tube aligned with each other, which is critical for fit-up.

{% include figure.html src="templateex.jpg" caption="Printable templates with a reference dimension" %}

## Fabrication

I scribed a centerline along each tube using flat square stock as a reference. I then lined the templates up with the centerline and spaced them using a measurement from SolidWorks.

{% include figure.html src="measure.jpg" caption="Measuring the distance between templates" %}

I rough-cut the tubes with an angle grinder, then refined them with a Dremel and an air tool closer to the template lines. After that it was repeated fitting and adjustment until everything seated properly. I also cleaned the tubes thoroughly with sandpaper, Scotch-Brite, and acetone.

<div class="figure-row">
{% include figure.html src="withpaper.jpg" caption="Checking fit with the template on" %}
{% include figure.html src="copingmeh.jpg" caption="Early fit" %}
{% include figure.html src="coped.jpg" caption="Coped joint" %}
</div>

<div class="figure-row">
{% include figure.html src="halffinish.jpg" caption="Fitting tubes on the car" %}
{% include figure.html src="nicecope.jpg" caption="Tubes in place" %}
</div>
