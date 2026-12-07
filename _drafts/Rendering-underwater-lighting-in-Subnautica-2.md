---
layout: post
title: "Rendering Underwater Lighting in Subnautica 2"
date: 2026-12-06 22:00:00 +0000
author: "Daniel Quach"
---

## How we setup underwater lighting

The order of configuration matters. \
Underwater lighting is fundamentally radiative transfer. \
Lighting stacks up, it can be confusing to tweak it out-of-order.

### Configure the lighting first

In this step, we're configuring the lighting part.
This is the light to object path.
We recommend to disable fog for the pass.

* At this stage, we're trying to get the top to bottom fade \
Set the lighting to zenith and distance to a small values (around ~1).
Every other settings to be set to neutral values (Extinction to white, albedo to white)
    * Set the camera near the water surface and setup the tint of the lighting
    * Set the camera near the bottom of the volume and setup distance to get the desired tint
* This stage is not physically correct but helps bringing direct lighting to sunrise/sunset where lighting can get really dark \
Set the lighting to sunset/sunrise
    * Tweak sunlight bias
* Then we want to tweak the top down fade extrema
    * Start Depth Bias moves the top of the water transmittance
    * Neutralisation controls the minimum amount of lighting we get at the bottom

### Configure the fog afterwards

At this stage, lighting should have some resemblance to water.
This stage dictates visibility of objects.
We're configuring object to camera path.

* Fog albedo gives you the tint of the haze caused by your participating media
* Water fog distance allows you to setup visibility
By design, we split camera path into 2 sections:
    * Near, low haze part where scattering is quite low.
    * Far, high haze part where water is thick and you can barely see shapes
* Then last bit, we allow edge fade given a distance and do this fade either on XYZ or XY-Z splitted
