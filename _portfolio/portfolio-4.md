---
title: "Servo Motor Controller Circuit"
excerpt: "A breadboard circuit that measures a motor's speed and corrects it automatically."
collection: portfolio
order: 7
teaser: finalbreadboard.jpg
tools: [Analog circuits, Digital logic, Oscilloscope]
---

## Overview

This circuit measures a motor's speed, compares it to a setpoint, and adjusts the drive voltage to correct the difference.

{% include figure.html src="circuitsketchfull.jpg" caption="Complete circuit" %}

## Speed Sensing and Clock Generation

A phototransistor and a slotted disk measure the motor speed. Each time a slit passes through the light beam it generates a pulse, creating a clock signal proportional to motor speed. The signal passes through a Schmitt inverter to reduce noise before it reaches the counter.

## Counting and Latching

The cleaned clock signal feeds two cascaded 8-bit counters, producing a 16-bit count over a fixed time window. This value represents the current motor speed. A D-latch captures the count so it can be processed while the next measurement begins.

<div class="figure-row">
{% include figure.html src="latchcircuit.jpg" caption="Latch and reset schematic" %}
{% include figure.html src="latch-circuit.jpg" caption="Latch and reset on the breadboard" %}
</div>

## Timing and Reset

A reset pulse generator sends a delayed reset shortly after each latch event, so the speed is measured in discrete intervals and the count doesn't run on.

<div class="figure-row">
{% include figure.html src="delay-pulse.jpg" caption="Delay pulse" %}
{% include figure.html src="reset-pulse.jpg" caption="Reset pulse" %}
</div>

## Digital-to-Analog Conversion

An R-2R ladder DAC converts the latched value into an analog voltage proportional to motor speed, with each bit contributing a weighted voltage. A buffer with a high input impedance follows the DAC to prevent loading effects.

<div class="figure-row">
{% include figure.html src="buffer.jpg" caption="D-latch, R-2R ladder, and buffer schematic" %}
{% include figure.html src="bbreadboard.jpg" caption="The same stage on the breadboard" %}
</div>

## Error Amplification and Motor Drive

An error amplifier compares the speed signal to a setpoint voltage, and its output adjusts the motor drive voltage to correct speed deviations. This signal drives a BJT, which amplifies the current to power the motor. A flyback diode protects against back EMF when the motor is switched off.

<div class="figure-row">
{% include figure.html src="erroramplifier.jpg" caption="Error amplifier schematic" %}
{% include figure.html src="error-amplifier.jpg" caption="Error amplifier on the breadboard" %}
</div>
