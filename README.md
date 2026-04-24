# FINAL-PROJECT
----
- Name: Aaliyah Nicole O. Javier
- Student number: 20221132101
- Subject & Section: NEC 3202 - 3ECE-2A
- Professor: Engr. Carlo E. Palanca Jr., ECT
----
# RC Race Car (ESP8266 + TB6612FNG)

## Introduction
This project is a small race car designed using an ESP8266 as the main controller and a TB6612FNG motor driver to control two DC motors. The system demonstrates basic wireless control, motor interfacing, and differential drive movement.

## Project Description
The RC car uses two N20 DC motors for movement and a caster wheel for balance. The ESP8266 sends control signals to the TB6612FNG motor driver, which drives the motors forward, backward, and for turning. Using an app "remote.xy" as a controller.

The physical dimension of the chassis is approximately **10 cm (width) x 15 cm (length)**, making the design compact and lightweight.

The design focuses on simplicity and functionality, while also considering stability, wiring reliability, and proper motor control.

weight: 239 grams with attachment, 231 grams without attachment

## List of Materials
- ESP8266 (NodeMCU)
- TB6612FNG Motor Driver
- 2x N20 DC Motors (with wheels)
- 1x Caster Wheel
- 2x 18650 Batteries
- Jumper Wires
- Universal PCB
- Female Header
- Spacer
- Nuts and Bolts
- Chassis / Base Platform

## Wiring Diagram

<p align="center">
  <img src="https://github.com/user-attachments/assets/ee6fcd03-9f27-4c4a-af48-907f862dfe97" width="700"/>
</p>

<p align="center">
  <b>Figure 1.</b> Wiring Diagram of the RC Race Car System
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/8ff67640-6fa3-4a4c-85c1-708d43635bf5" width="500"/>
</p>

<p align="center">
  <b>Figure 2.</b> Pinout of ESP8266
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/3d6db255-95d6-4c3a-800a-13780e9f8266" width="500"/>
</p>

<p align="center">
  <b>Figure 3.</b> Pinout of the TB6612FNG Motor Driver
</p>

## Mechanical Structure Views

<table align="center">
<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/48e25e41-5c01-48c5-9908-d78d874f98e0" width="300"/><br>
<b>Figure 4.</b> Top View
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/0beb9edf-79d2-488d-90be-648970f3a4b0" width="300"/><br>
<b>Figure 5.</b> Bottom View
</td>
</tr>

<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/eeed4667-c888-4d8e-aab3-b4717c4314db" width="300"/><br>
<b>Figure 6.</b> Front View
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/f76598eb-d3ef-494c-bd4f-460d4fbeb2c0" width="300"/><br>
<b>Figure 7.</b> Back View
</td>
</tr>

<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/c2fd3da6-ff0d-45cd-9c81-753136f490de" width="350"/><br>
<b>Figure 8.</b> Left Side View
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/f579be69-daa0-4fdc-9f97-78f95405b981" width="350"/><br>
<b>Figure 9.</b> Right Side View
</td>
</tr>

<tr>
<td colspan="2" align="center">
<img src="https://github.com/user-attachments/assets/541fcb78-b93e-4aa9-9746-39762bef83d3" width="700"/><br>
<b>Figure 10.</b> Isometric View
</td>
</tr>
</table>

## Code

<p align="center">
  <img src="https://github.com/user-attachments/assets/8d74a58e-5c5d-4272-8123-8395dc1270f1" width="700"/><br>
  <img src="https://github.com/user-attachments/assets/969bff57-44ae-46c1-bae5-7394366dbef2" width="700"/><br>
  <img src="https://github.com/user-attachments/assets/dfcbd220-bc40-4dbf-82fa-97deadf7346a" width="700"/><br>
  <b>Figure 11.</b> Code
</p>

## Sample Videos

<p align="center">
  <img src="https://github.com/user-attachments/assets/9e969493-fb2a-4944-9e7d-1edb6509ea09" width="250"/>
</p>

<p align="center">
  https://drive.google.com/drive/folders/1QVqD4tD2xSlAiUcl9C4YUOlIgudRmwlL?usp=share_link
</p>

## Pictures
<table align="center">
<tr>
<td><img src="https://github.com/user-attachments/assets/44fe3637-3cb0-4071-9684-f01bb6625b8f" width="400"/></td>
<td><img src="https://github.com/user-attachments/assets/3e5c1179-a211-4e8f-bb9d-53026a6cc000" width="400"/></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/e38cae10-a319-45f5-ae43-24f9a099513d" width="400"/></td>
<td><img src="https://github.com/user-attachments/assets/302db328-1551-4493-99f0-1cdc17419d57" width="400"/></td>
</tr>
</table>


## Screenshot of Approval

<p align="center">
  <img src="https://github.com/user-attachments/assets/8c8c91f4-bf80-46c2-b2f0-5e0fc8206755" width="700"/>
</p>

## Conclusion
This project demonstrates the implementation of a simple RC mobot using an ESP8266 and a TB6612FNG motor driver. Throughout the development process, I encountered several challenges, especially in understanding the correct pin configuration of the ESP8266 and properly interfacing it with the motor driver. Troubleshooting took a significant amount of time, since even small issues such as loose jumper wires or unstable connections could prevent the system from working properly.

I also had fun participating in the competition with my classmates. It made the project more enjoyable and gave a chance to see different designs and approaches from others. Given the opportunity, I would gladly do this kind of activity again since it was both challenging and enjoyable.

Overall, this project helped me better understand microcontroller programming, motor control, and the importance of proper wiring and hardware setup. It also improved my problem-solving skills, especially when dealing with unexpected issues during testing.
