---
layout: page
title: Projects
subtitle: What I've been working on
---

## Fall 2026: Haptic Sensory Feedback System for Prosthetic Grip Sensing
#### The Problem: Sensory Restoration
While body-powered prosthetics offer more control than traditional passive devices, they still don't provide feedback to the user. This is a significant barrier to __embodiment__ (feeling an external device as part of one's body) that limits a prosthetics user's dexterity and ultimate quality of life. Through my ECE 1100 Discovery Project, I sought ways to provide communication from the device to the user and build foundational Electrical and Computer Engineering skills. My starting idea was starting idea was to build a low-cost, closed-loop sensory feedback prototype that measures grip pressure on a prosthetic finger and communicates it back to the user.

![Haptic Sensory Feedback Circuit Overview](/assets/img/Discovery%20Project%20General%20Image%20.png)

My starting idea was to build a closed-loop sensory feedback prototype for prosthetic limbs. Using the e-NABLE Phoenix Hand v3 for the foundation, my concept mounts a Force-Sensitive Resistor (FSR) on a 3D-printed finger and links it to an Arduino Uno microcontroller to measure applied grip pressure. The system translates this pressure into dual user feedback through a coin vibration motor (driven via PWM with an NPN transistor and flyback diode) that buzzes with variable intensity based on force and an RGB LED that changes color based on grip strength. Together, these outputs offer tactile and visual cues as applied force shifts between pressure zones.

#### The Process: Skill Development

The project centered on two components, adapting the prosthetic hand geometry to  accommodate the additional circuitry, and simulating said sensing-and-feedback circuitry in Tinkercad. I ran into roadblocks when fitting components into the tight prosthetic cavity, defining pressure thresholds, and distinguishing the vibration motor and RGB LED responses so they contributed uniquely to the combined output. These challenges were resolved through iterations on the CAD modifications and prints, and testing threshold behavior step by step. 

##### Skills refined: 
 **CAD, 3D Printing, Circuit Design:** Prior experience from my Engineering Graphics and Digital Systems coursework helped with the broad strokes of the project, particularly when modifying the original Phoenix Hand v3 to house the full hardware. Specific additions included an index-finger pad for the FSR, opening a route near the string chamber for the RGB LED, and widening the cuff to house the microcontroller, breadboard, and actuator parts. I also applied circuit and breadboard fundamentals to wire power, ground, current-limiting resistors, transistor switching, and flyback protection across the four pressure states below.
   
<table>
  <tr>
    <td><img src="/assets/img/TinkerCAD%20Circuit%20Phase%201.png" alt="Phase 1: Minimal Pressure Applied"></td>
    <td><img src="/assets/img/TinkerCAD%20Circuit%20Phase%202.png" alt="Phase 2: Light Pressure Applied"></td>
  </tr>
  <tr>
    <td><img src="/assets/img/TinkerCAD%20Circuit%20Phase%203.png" alt="Phase 3: Moderate Pressure Applied"></td>
    <td><img src="/assets/img/TinkerCAD%20Circuit%20Phase%204.png" alt="Phase 4: Heavy Pressure Applied"></td>
  </tr>
</table>

##### Skills learned
**Embedded C++ and Arduino Uno:** Using Youtube tutorials and [Adafruit](https://learn.adafruit.com/), I learned how the Arduino worked and got a general grasp of C++. Specifically, I learned how to read analog sensor values, constrain and map pressure readings to the PWM output, color RGB color states, and print serial telemetry, building on prior Java knowledge to write structured control logic. 
![Arduino C++ Control Code](/assets/img/C++%20Code.png)

#### The Outcome

My main success this semester was printing and assembling the adapted Phoenix Hand v3 hardware while verifying the four-stage circuit response in Tinkercad. I plan to complete physical breadboard assembly, integrate the wired circuit onto the prosthetic hand, and test real-world responsiveness next. Completing this project reinforced my interest in closed-loop systems, embedded programming, and human-centered neurotechnology that aligns with my threads. I plan to keep expanding this prototype moving forward and use my knowledge from this project to inform future research in prosthetic design, sensory feedback restoration, and brain-machine interfaces.

##### Remaining skills
**Hardware Troubleshooting, Breadboard Circuit Assembly, Soldering**

![Adapted Phoenix Hand v3 Prosthetic Prototype](/assets/img/Prosthetic%20Hand.png)
