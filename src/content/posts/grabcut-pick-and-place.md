---
title: Trying GrabCut in a pick-and-place simulation
description: Using OpenCV and an RGB-D camera to trace each part's outline and decide whether a UR5e should pick it up.
date: 2026-12-13
---

Today I’ll show how to use OpenCV to trace a part’s outline and decide whether a robot should pick it up.

## The task

I put five parts on a table in MuJoCo. The UR5e had to pick up the two that matched the reference: a rectangular plate with a centered hole and a height of **24 mm**. One was red, the other was green, and they were rotated at different angles.

![Five parts on the table, with two matches](../../assets/posts/grabcut/selection.png)

## Segmenting and measuring

I use GrabCut to extract each part’s outline from the image. The RGB-D camera lets me measure that outline in millimeters and calculate the part’s height above the table. I compare the outline with the DXF drawing and the height with the separately specified 24 mm target.

![Segmentation mask for all five parts](../../assets/posts/grabcut/mask.png)

![Depth map of the five parts before pickup](../../assets/posts/grabcut/depth.png)

*Depth from the same overhead view. Brighter pixels are closer to the camera. The 48 mm plate at the lower left stands out against the shorter parts.*

The holes show up as black gaps in the mask, so I can measure their diameters as well as the outer outlines. The depth map gives me the height above the table and the point the suction cup needs to reach.

### The pipeline

```text
image, depth = RGBDCamera()
masks = GrabCut(image, seeds = parts_above_table(depth))

matches = []
for each mask:
    outline, height = Measure(mask, depth)
    if Compare(outline, height, dxf_drawing, target_height_mm = 24):
        matches.append(mask)

for each part in matches:
    PickAndPlace(grasp_point(part, depth))
```

## Result

The **48 mm** plate had the right outline but was too tall. The blue plate had a larger hole, and the third had the right height but no hole. The UR5e left those three on the table and moved the two matching plates to separate drop-off areas using an idealized suction grip.

![The UR5e picks and places both matching parts](/posts/grabcut/pick-and-place.webp)

## Setup

- **Simulator:** MuJoCo, driven from Python.
- **Robot:** Universal Robots UR5e from MuJoCo Menagerie.
- **Camera:** a fixed virtual camera added with `world.add_camera()`. It points straight down from **83 cm above the table** and has a **48° vertical field of view**. MuJoCo renders a color image and a per-pixel depth map from the same viewpoint. [Cameras in MuJoCo](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-camera)

You can call the same GrabCut algorithm from C# through OpenCvSharp. For a physical setup, use a camera that provides aligned color and depth images and calibrate it relative to the robot. [GrabCut in OpenCvSharp](https://shimat.github.io/opencvsharp_docs/html/a362647d-4242-e3c6-7e79-e151d8e3e1d0.htm)

## Try it

The code is on my GitHub. To try the demo locally, follow the README and run `pick_by_shape.py`. It saves the mask, measurements for each part, and an animation. [Demo repository](https://github.com/julenuribarren/robot-segmentation-pick-and-place) · [Run the demo](https://github.com/julenuribarren/robot-segmentation-pick-and-place#run-the-demo)
