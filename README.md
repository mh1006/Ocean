# Ocean 
>**OpenHCI'23 Workshop Final Project| Jul 2023 - Aug 2023**

>This repository serves as an archive of the project state as of Aug 13, 2023.

## Product Overview
In modern society, phone notifications frequently disrupt our concentration and can even affect our emotional well-being. This constant stream of alerts not only diverts our attention but also results in decreased productivity. Conversely, missing important messages often leads to feelings of anxiety. Therefore, it is essential to find an effective way to achieve balance.

Ocean is an interactive device that helps users reduce anxiety caused by notification interruptions, enabling a more focused and mindful experience while they can receive important messages.

## Tech Stack
* **Hardware**: Arduino (Wi-Fi enabled), Potentiometer (Variable Resistor), 16x2 LCD Display, NFC Tags, and Buttons.
* **Languages**: C/C++ (Hardware firmware), JavaScript (Web simulation).
* **Communication**: MQTT (EMQX Broker) for IoT data; WebSockets for real-time UI updates.
* **Web Framework**: Node.js & Express (Backend); HTML/CSS (Frontend).
* **Design**: Figma (UI/UX) and UX Research methodologies (Qualitative interviews, User Journey Mapping).

## Repository Structure
Based on the project files, this repository is organized into the following directories:
* **arduino/**: CManages hardware-software integration by reading analog inputs from the cork knob and transmitting simulated message data to the mobile app over Wi-Fi.
* **software_messageSimulation/**: Contains the programming for the simulated message transmission device. This allows testers to simulate receiving messages from different contacts using physical buttons during demonstrations.
* **doc/**: Documentation assets.

## Hardware Components
The physical components of the Ocean prototype include:
* **Arduino**: The core microcontroller that reads sensor inputs and connects to the network via Wi-Fi.
* **Variable Resistor**: Used within the bottle's cork to set the study timer.
* **16x2 LCD Display (I2C)**: Provides real-time visual feedback for the countdown timer and system status without requiring phone interaction.
* **NFC Tag**: Embedded on the bottle to automatically launch the companion app using the phone's shortcut function.
* **Message Simulator Buttons**: Physical buttons (red and blue) wired to the Arduino to trigger "important" and "unimportant" test messages over Wi-Fi during demonstrations.

<p align="center">
  <img src="docs/prototype.png" width="800" title="Prototype">
  <br>
  <em>Ocean Prototype</em>
</p>

## Contributions
#### Individual Responsibilities
* **Device Electronics Design**: Selected components, planned circuitry.
* **Programming**: Established data transfer from sensors to the mobile app, simulate message transmission between contacts.
#### Collaborative Responsibilities
* **Concept Development**: Brainstorming on the topic and the solutions.
* **Preliminary Research** (Literature Reviews)
* **User Research** (Qualitative Interview)

## Team
This project received the **Best Research Award** in OpenHCI’23 workshop Final Competition, hosted at National Taiwan University.

* **Team Members**: Ming-Hua Hsieh, Yen-Yu Tung, Tsai-Ying Lin, Yi-Hua Lai, Tin-Chen Lu, and Ching-Chu Liu.
* Location: Taipei, Taiwan.