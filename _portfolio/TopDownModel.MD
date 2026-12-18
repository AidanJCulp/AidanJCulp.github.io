---
title: "Ultrasound Probe Prosthetic"
excerpt: "A prosthetic design designed to fit various ultrasound probes for a nurse with a partially amputated hand."

header:
  image: /assets/img/ProstheticHeader.jpeg
  teaser: /assets/img/ProstheticSolo.jpeg

gallery:
  - image_path: assets/img/ProstheticWrist.jpeg
  - image_path: assets/img/ProstheticSolo.jpeg

---
## The Need

The ultrasound probe prosthetic was designed for an ER nurse as part of a class project. She has a partially amputated left hand and needs a device that allows her to securely hold and operate an ultrasound probe. The main challenge of this design is that she has carpals and partial metacarpals but no phalanges (fingers), preventing her from gripping a probe conventionally

The primary design parameters for the prosthetic were that it must be quick to equip, easy to sterilize, sturdy, and compatible with two different ultrasound probes.

---
## Hybrid Modeling and In-Context Components

I used Fusion 360’s hybrid modelling feature to design the prosthetic. This modeling approach was crucial for establishing geometric relationships between components and ensuring that the prosthetic was customized to the nurse.

### Wrist Component

I was provided a 3D scan of Ellie’s forearm and palm. Using this scan as a reference, I selected three ideal points to establish a plane at a location for a wrist bracelet. I then created offset planes in front of and behind the original wrist plane.

By projecting the geometry of the arm onto each plane, I created cross-sections with offsets of 0.5 mm and 3 mm to establish clearance and wall thickness. I then lofted between the cross-sections to form the fitted wrist component.

### Hand Component

I used a similar process to design the hand component. I created 5 planes perpendicular to the wrist, projected the geometry of the hand onto each plane, and applied offsets to generate cross-sections. Lofting between these cross-sections produced a cast-like component following the contour of her hand. Using top down modelling, I directly referenced the nurse’s anatomy rather than relying on approximations.

### Probe Integration

I positioned the ultrasound probes relative to the hand assembly. Once the probes were positioned, I went back to the wrist component, projected the back portion of the probe, and designed a back support for the probe attached to the wrist strip. The top down modeling approach allowed the geometry of the prosthetic to be driven by both anatomy and the dimensions and positioning of the ultrasound probes.

---
## Final CAD Model

<iframe
  src="https://a360.co/4u512NW?mode=embed"
  width="100%"
  height="600"
  frameborder="0"
  allowfullscreen>
</iframe>

[Open CAD Model in Fusion](https://a360.co/49o4SZ1)

<p align="center">
  <img src="{{ '/assets/img/ProstheticWrist.jpeg' | relative_url }}" alt="Prosthetic Wrist" width="500">
</p>

---
