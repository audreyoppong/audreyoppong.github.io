---
layout: page
title: Projects
subtitle: What I've been working on
---

## Fall 2026: Haptic Sensory Feedback System for Prosthetic Grip Sensing
#### The Problem: Sensory Restoration
While body-powered prosthetics offer more control than traditional passive devices, they still don't provide feedback to the user. This is a significant barrier to __embodiment__ (the acceptance of an external device as part of one's body) and a prosthetics user's ultimate quality of life. Through this discovery project, I sought ways to provide communication from the device to the user and build foundational Electrical and Computer Engineering skills. 

![Haptic Sensory Feedback Circuit Overview](assets/img/Discovery%20Project%20General%20Image%20.png)

My solution is a closed-loop sensory feedback prototype for prosthetic limbs. Basing the limb on the e-NABLE Phoenix Hand v3, the final product mounts a Force-Sensitive Resistor on a 3D-printed finger and links it to an Arduino microcontroller to measure applied grip pressure. The system translates this pressure into dual user feedback through a coin vibration motor that buzzes with variable intensity based on force and an RGB LED that changes color to give visual feedback based on grip strength.

#### The Process: Skill Development
The bulk of the was spent altering preexisting 3D model to accommodate the additional circuitry. Several iterations were printed, built, and tested before I finally moved onto modeling the circuit. 
  - Skills refined: CAD, 3D Printing, Circuit Design
    - Prior experience from my Engineering Graphics and Digital Systems courses helped with the broad strokes of the project, particularly when modifying the original Phoenix Hand v3 to house the full hardware. Specific additions included a pad on the index finger for the FSR, adding a hole in the string chamber for the RGB LED, and widening the cuff to accommodate the Arduino microcontroller, vibration motor, and breadboard. I also was able to maneuver the breadboard based on knowledge from my ECE course.
   
<table>
  <tr>
    <td><img src="assets/img/TinkerCAD%20Circuit%20Phase%201.png" alt="Phase 1: Minimal Pressure Applied"></td>
    <td><img src="assets/img/TinkerCAD%20Circuit%20Phase%202.png" alt="Phase 2: Light Pressure Applied"></td>
  </tr>
  <tr>
    <td><img src="assets/img/TinkerCAD%20Circuit%20Phase%203.png" alt="Phase 3: Moderate Pressure Applied"></td>
    <td><img src="assets/img/TinkerCAD%20Circuit%20Phase%204.png" alt="Phase 4: Heavy Pressure Applied"></td>
  </tr>
</table>

![Phase 1: Minimal Pressure Applied](assets/img/TinkerCAD%20Circuit%20Phase%201.png){: width="49%"} ![Phase 2: Light Pressure Applied](assets/img/TinkerCAD%20Circuit%20Phase%202.png){: width="49%"}
![Phase 3: Moderate Pressure Applied](assets/img/TinkerCAD%20Circuit%20Phase%203.png){: width="49%"} ![Phase 4: Heavy Pressure Applied](assets/img/TinkerCAD%20Circuit%20Phase%204.png){: width="49%"}

  - Skills learned: C++ coding, Arduino Uno 
    - Using Youtube tutorials and [Adafruit](https://learn.adafruit.com/), I learned how the Arduino worked and got a general grasp of C++, which is quite similar to Java. The trickiest part was determining the thresholds for each pressure zone and distinguishing the vibration motor outputs from the RGB LED outputs.

![Arduino C++ Control Code](assets/img/C++%20Code.png)

#### The Outcome

![Adapted Phoenix Hand v3 Prosthetic Prototype](assets/img/Prosthetic%20Hand.jpg)

My final product will be a functional wearable prototype that detects varying levels of pressure applied to the FSR. The system will output a continuous PWM vibration intensity that corresponds to grip force and dynamically transition the RGB LED from Green (light) to Yellow (medium) to Red (high) based on pressure level.

Successes: A final adapted prosthetic hand was printed and built.
Next steps: Bring it to life! 
I plan to wire and program the circuit itself so it may be combined with the prosthetic hand to form a functional wearable prototype.

Remaining skills: Hardware Troubleshooting, Breadboard Circuit Assembly, Soldering

Takeaway: Furthered interest in programming, circuit design, and closed-loop systems.

