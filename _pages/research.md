---
layout: page
permalink: /research/
title: research
description: Making metal parts without dedicated dies, using robots, mechanics and simulation.
nav: true
nav_order: 1
---

In incremental forming, a simple tool moves along a programmed path and shapes a metal sheet a little at a time, so no part-specific die is needed. When an industrial robot moves the tool, the process is called roboforming. My work asks how far the metal can be formed before it fractures, how accurate the finished part is, and how to improve both.

<div class="area-grid">
  <div class="area">
    <h3>Robot-assisted forming</h3>
    <p>Toolpath strategies, multi-stage preform design and robot-based forming of sheet metal parts.</p>
  </div>
  <div class="area">
    <h3>Geometric accuracy</h3>
    <p>Separating the effects of tool deflection, springback and robot compliance on the final shape.</p>
  </div>
  <div class="area">
    <h3>Damage and fracture</h3>
    <p>Phenomenological ductile damage models and fracture forming limits for sheet metal.</p>
  </div>
  <div class="area">
    <h3>Heat-assisted forming</h3>
    <p>Friction and hybrid heating to form lightweight, hard-to-form alloys such as magnesium.</p>
  </div>
  <div class="area">
    <h3>Finite element simulation</h3>
    <p>Models of forming, fracture and thermo-mechanical behaviour, and faster alternatives to full simulation.</p>
  </div>
  <div class="area">
    <h3>Robotics and automation</h3>
    <p>Autonomous workcells, hybrid robotic manufacturing and digital twins at the CHARM Lab.</p>
  </div>
</div>

## Robot-assisted sheet metal forming

I study how the toolpath and the asymmetry of a part affect how far a sheet can be formed, and how to design intermediate shapes (preforms) for multi-stage forming. At IIT Madras I helped set up a robot-assisted forming facility and develop a vertical fixture for full-scale automotive parts.

Related papers: [preform design for multi-stage forming](https://doi.org/10.1007/s12289-025-01927-2) (2025), [feature-based and space-filling toolpaths](https://doi.org/10.1007/s12289-023-01781-0) (2023).

## Geometric accuracy

Robots are flexible but less stiff than machine tools, so formed parts deviate from the design. I combine experiments, simulation and analytical methods to estimate how much of the error comes from the tool, springback and the machine itself.

Related papers: [sources of geometric inaccuracy in roboforming](https://doi.org/10.1038/s41598-024-70746-3) (2024), [effect of robot configuration](https://doi.org/10.1145/3610419.3610471) (2023).

## Ductile damage and fracture

Incremental forming lets metal stretch well past the usual necking limit until it fractures. I evaluate damage models that predict this point, measure fracture forming limits, and have proposed dislocation density as a damage variable. An analytical method that tracks damage outside the finite element software cut computation time by up to half.

Related papers: [uncoupled ductile damage models](https://doi.org/10.1016/j.cirpj.2022.02.023) (2022), [a path-independent damage variable](https://doi.org/10.1080/02670836.2022.2123123) (2023), [analytical damage prediction](https://doi.org/10.1088/1757-899X/1238/1/012024) (2022).

## Heat-assisted forming

Magnesium alloys are light but hard to form at room temperature. I study how local friction heat and hybrid heating improve formability, and the deformation mechanisms behind the improvement.

Related paper: [incremental forming with hybrid heating](https://doi.org/10.1016/j.jmapro.2023.09.017) (2023).

## Robotics and mechatronics

At Chanakya University I am building the [CHARM Lab]({{ '/projects/charm_lab/' | relative_url }}), which works on autonomous workcells, robot-assisted manufacturing and digital twin simulations.

<div class="cta-row">
  <a class="primary" href="{{ '/students/' | relative_url }}">Interested? See the page for students</a>
</div>
