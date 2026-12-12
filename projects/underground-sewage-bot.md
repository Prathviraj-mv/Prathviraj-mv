# Underground Sewage Bot

[← Back to the portfolio](../README.md) · [Project repository ↗](https://github.com/Prathviraj-mv/Underground-drainage-and-sewer-Health-Monitoring-Robot)

A wheeled inspection rover prototype for viewing the inside of underground sewage pipes. Our team built it with two pan-tilt cameras and a three-servo arm, and won the **SUSTAINIQ 2026** hackathon.

## Rover build

| Assembled rover | Chassis and mast CAD |
| --- | --- |
| ![Compact wheeled sewage rover on a workbench](../images/underground-sewage-bot/prototype.webp) | ![CAD render showing the wheeled rover and raised sensor mast](../images/underground-sewage-bot/rover-cad.png) |

[Sensor mast](../images/underground-sewage-bot/sensor-mast.webp) · [Overhead prototype view](../images/underground-sewage-bot/prototype-overhead.jpg) · [Front view](../images/underground-sewage-bot/prototype-front.jpg) · [Top-view CAD](../images/underground-sewage-bot/rover-cad-top.png) · [Annotated chassis drawing](../images/underground-sewage-bot/chassis-drawing.png)

## Pipe inspection view

The rover uses YOLO to flag possible defects in the camera feed. Depth Anything V2 estimates scene depth, and optical flow helps visualize motion. The demo interface overlays detections on the camera view looking down the pipe.

![Inspection interface showing an annotated camera view looking down the pipe](../images/underground-sewage-bot/pipe-inspection-view.png)
