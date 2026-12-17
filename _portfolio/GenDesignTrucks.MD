---
title: "Generative Design Truck Project"
excerpt: "A lightweight skateboard truck hanger with an integrated motor mount optimized using generative design and powder bed fusion."

header:
  image: /assets/img/PliersRender.png
  teaser: /assets/img/PliersStill.jpeg

gallery:
  - image_path: assets/img/Pivot.gif
  - image_path: assets/img/MotorRotation.gif
  - image_path: assets/img/TruckIRL.jpeg
  - image_path: assets/img/GenHangerRender.png
  - image_path: assets/img/PowderPrint.jpeg

---
## Combined Loading Conditions

| Load Case | Left Vertical Load (N) | Right Vertical Load (N) | Lateral Load (N) | Braking Load (N) | Motor Torque (N·m) | Belt Force (N) |
|---|---:|---:|---:|---:|---:|---:|
| LC1 - Normal Riding | 225 | 225 | 0 | 0 | 0 | 0 |
| LC2 - Acceleration | 225 | 225 | 0 | 0 | 8 | 600 |
| LC3 - Left Carving | 225 | 225 | -225 | 0 | 0 | 0 |
| LC4 - Right Carving | 225 | 225 | 225 | 0 | 0 | 0 |
| LC5 - Road Impact | 550 | 550 | 0 | 0 | 0 | 0 |
| LC6 - Braking | 225 | 225 | 0 | 180 | 0 | 0 |

---
## Generative Design Results

### AlSi10Mg Aluminum

<iframe
  src="https://a360.co/4kh9037?mode=embed"
  width="100%"
  height="600"
  frameborder="0"
  allowfullscreen>
</iframe>

[Open Aluminum Model in Fusion](https://a360.co/4kh9037)

### 17-4 PH Stainless Steel

<iframe
  src="https://a360.co/4tZT3l0?mode=embed"
  width="100%"
  height="600"
  frameborder="0"
  allowfullscreen>
</iframe>

[Open Stainless Steel Model in Fusion](https://a360.co/4tZT3l0)


---

# Gallery

{% include gallery caption="3D-Printed Pliers — Design Iterations and Final Prototype" %}

---

# References

* [Needle-Nose Print-in-Place Pliers — MakerWorld](https://makerworld.com/en/models/1036900-pliers-needle-nose-print-in-place-three-sizes#profileId-1020896)
* [3D-Printable Pliers — MakerWorld](https://makerworld.com/en/models/649072-pliers-3d-printable-tool#profileId-576450)
