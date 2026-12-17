---
title: "Microfluidics"
excerpt: "Microfluidics project using two levels of pinch flow fractionation to separate small and large particles."

header:
  image: /assets/img/FluidicsCast.jpeg
  teaser: /assets/img/FluidicsTesting.jpeg

gallery:
  - image_path: assets/img/FluidicsSetup.jpeg
  - image_path: assets/img/FluidicsDraw.jpeg
  - image_path: assets/img/FluidicsMold.jpeg

## Introduction

---
### Pinch Flow Fractionation
Pinch flow fractionation (PFF) is a technique using diffusion to separate particles, cells, and other materials according to their size. It uses two input channels, one with the particles and the other with a buffer, and it carries differently sized particles and the buffer to unique outlets. Due to surface tension, laminar flow, and diffusion, the particles separate.

### Enhanced Pinch Flow Fractionation
Enhanced pinch flow fractionation (EPFF) further separates particles by creating a new pinched region that leads to a new diffusion region. The small and large particles both separate after the original pinch flow and enter the second pinched region at a greater distance apart then in the initial pinched region. When diffusion happens again, the already greater separation between the two particles increases, making it easier to capture particles of different sizes.

<p align="center">
  <img src="{{ '/assets/img/FluidicsCast.jpeg' | relative_url }}" alt="Microfluidic Cast" width="500">
</p>

### Application of PFF
One application of pinched flow fractionation is in sorting white blood cells out from other particles. For example, in one study, they used mock beads to simulate sorting 10 μm white blood cells from 3.5 μm milk fat globules and 30 μm cancer cells in dairy cows. They found that the microfluidic device was successful at separating the 10 and 30 μm particles. The main benefit for using PFF over other techniques such as filters is cell vitality. Filters can provide more resistance and damage to cells than would be found using pinched flow fractionation.

### Microfluidic PFF in Action
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/BK7Q-bnhm8Y"
  title="Microfluidic Device Demonstration"
  frameborder="0"
  allowfullscreen>
</iframe>

---
## Design 
When designing the enhanced pinch section, I calculated the height of the particles after diffusion out of the pinch section using the pinch width and their radius. By using the lowest height of a particle as the bottom of the enhanced pinch section, all of the particles would travel through the enhanced pinch section.

![Microfluidic Drawing](/assets/img/FluidicsDraw.jpeg)
<p align="center">
  <img src="{{ '/assets/img/FluidicsDraw.jpeg' | relative_url }}" alt="Microfluidic Drawing" width="500">
</p>

To design outlet boundaries for small particles, large particles, and buffer flow, I needed to estimate the particle locations at the end of the fluidic device. Using the height of particles before they entered the enhanced pinch section, I calculated the positions of the particles after they diffused out of the enhanced pinch. After finding the midpoint between the largest small particle and the smallest large particle, I established this point as the center of the boundary between small and large particles outflow. I then placed the center of the boundary between the buffer flow and the large particles at the top of the divider. I centered the outlets between the boundary points to reduce any potential flow resistance.

<p align="center">
  <img src="{{ '/assets/img/FluidicsTesting.jpeg' | relative_url }}" alt="Microfluidic Testing" width="400">
</p>

To ensure that each outlet received the same flow rate I found the distances at the entrance of each outlet and across the fluidic device. By dividing each distance by the total distance, I was able to determine the flow ratio for each outlet.

<p align="center">
  <img src="{{ '/assets/img/FluidicsSetup.jpeg' | relative_url }}" alt="Microfluidic Setup" width="400">
</p>

---
## Instructions

| Step | Process | Instructions |
| :---: | :--- | :--- |
| 1 | CAD Modeling | Design the mold in Autodesk Fusion with a minimum channel height of 100 μm. |
| 2 | Resin Printing | Print the mold using the Form 4 SLA printer. |
| 3 | IPA Washing | Wash for 5 minutes on the build plate and 5 minutes after removal. Do not exceed 15 minutes total. |
| 4 | Drying | Dry the mold upside down for 30 minutes. Prevent IPA pooling. |
| 5 | UV Curing | Cure for 60 seconds at room temperature with supports attached. |
| 6 | Support Removal | Remove supports without touching the mold interior. |
| 7 | PDMS Casting | Cast PDMS and cure overnight at 55°C. |
| 8 | Plasma Bonding | Demold the PDMS, plasma treat, and bond to a glass microscope slide. |

---
## Discussion 
### Why Resin Printing?
Resin printing is useful for pinch flow fractionation because it is precise enough to capture the features of the microfluidic design. The traditional manufacturing technique for fluidic molds is lithography. Lithography uses a photomask created by a laser writer which is laid across a negative photoresist applied to a silicone wafer. Light that passes through the mask cures the photoresist and forms the fluidic mold. However, a downside of this technique is that due to a demanding set of instructions, a cleanroom is required. Due to the cleanroom requirement, the standard technique is quite expensive, which limits the applications of fluidics.

A limitation with resin printing is that resin monomers can leak out of the resin printed device. This process can interfere with PDMS cross linking, leading to a loss of features and incomplete curing. However, we can minimize this impact by using a parylene coating which prevents the spread of resin monomers.

### Particle Size Factors
Two factors that set the lower limit on the particle size that can be separated with pinch flow fractionation are electrostatic force and surface roughness. Electrostatic force is a repulsive force that reduces further pinch separation if a particle is small enough. Another factor is surface roughness, which can impede and bump particles if they are small enough. 

### Future Changes
I believe that my design can be modified to handle a wider range of particle sizes. For example, I think more enhanced pinches could increase the separation between the particle sizes. This greater enhanced pinch could have two buffer channels by each pinch section. In addition, a wider base of the fluidic design would also increase the overall separation. Finally, a tighter, initial pinch could generate more separation. In the future, I would use a sharp edge by the outlets, as this would prevent a bottleneck of flow.

![Microfluidic Mold](/assets/img/FluidicsMold.jpeg)

---
**Reference:** [Sensors and Materials, Article SM3245](https://sensors.myu-group.co.jp/sm_pdf/SM3245.pdf)

