---
layout: project
title: Trubine Blade Design and Analysis
description: Class project with CAD and Ansys
technologies: [Fusion 360, Ansys, MATLAB]
image: /assets/images/BladeCAD.png
---

## Project Overview

The objective of this project was to design, manufacture, and experimentally evaluate a three-blade wind turbine rotor capable of generating mechanical power under specified wind conditions. The design was subject to several constraints, including a maximum blade length of 6 inches, compatibility with an existing hub, and an operating speed below 3,000 RPM. Our team selected a NACA 4415 airfoil for its relatively high thickness-to-chord ratio, which provided increased structural rigidity while maintaining favorable aerodynamic characteristics. The final blades had a length of 5.75 inches and incorporated a tapered chord and twisted pitch distribution.

## Design Process

Our team used Blade Element Momentum (BEM) theory to predict aerodynamic performance and guide the design process. We modified an existing MATLAB model to incorporate the selected airfoil's lift and drag coefficients and evaluate the expected torque and power across different rotational speeds. The model predicted a maximum mechanical power of 1.554 W at 1,000 RPM and a wind speed of 4 m/s. We then developed the blade geometry in CAD, verifying that the design satisfied the dimensional constraints and was compatible with the provided hub. Preliminary structural calculations were also performed to evaluate blade bending stresses and ensure the design could withstand expected aerodynamic loading.

<img src="{{ '/assets/images/BladeCAD.png' | relative_url }}" width="450">

## Experimental Testing & Results

The completed three-blade rotor was tested in a wind tunnel using a magnetic particle brake to measure performance under varying loads. Our team collected wind velocity, rotational speed, torque, and mechanical power data at four freestream velocities: 5, 5.5, 6, and 7 m/s. MATLAB was used to analyze the results and generate power versus rotational speed and power coefficient versus tip speed ratio plots. The turbine achieved a maximum measured mechanical power of 0.488 W at 2,262 RPM and 7 m/s. Although the blades successfully met the dimensional and structural requirements, the turbine could not self-start at the originally predicted 4 m/s operating condition. This highlighted the importance of accounting for starting torque, mechanical losses, and actual system operating conditions when designing aerodynamic components.

<img src="{{ '/assets/images/PowerCoeffs.png' | relative_url }}" width="450">

## Individual Contribution

My individual contributions focused on blade CAD development and experimental performance analysis. I worked on translating the blade geometry into a 3D CAD model using airfoil coordinate data and spanwise blade parameters, incorporating the chord, pitch, and twist distributions along the blade. I also contributed interpreting the turbine's performance across different wind velocities, and communicating the results through the final report and presentation.