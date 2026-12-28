---
title: "Custom HE SayoDevice"
author: "Yassine Bouattane"
description: "Small 3-key macropad with magnetic switches and a rotary encoder "
created_at: "2026-11-15"
---

# November 15th: began setting up the project. 

Got familiar with Forge and Hack Club, and learned the rules and parameters for
designing custom hardware and firmware

<img width="1915" height="797" alt="image" src="https://github.com/user-attachments/assets/f629c13c-273c-4caa-ab2f-9388725f5263" />

Materials I will need
- microcontroller
- switches
- Hall effect sensors
- rotary encoder
- display screen
- USB-C port
- component casing

**Total time spent: 0h 47m**

#  November 16th: gathered parts for my KiCad schematic.

Researched all the components I will need for the SayoDevice
Learned how magnetic switches differ greatly from mechanical switches
Began working on the KiCad schematic; will begin wiring the next day

<img width="1917" height="1132" alt="Screenshot 2026-11-16 214539" src="https://github.com/user-attachments/assets/66278197-fa70-4cf1-9115-96f229639f28" />

**Total time spent: 0h 58m**

# November 20th: got every component needed, started to wire. 

Added more components into my KiCad schematic, including small parts like transistors and 
power flags, and wired the usb c receptacle on my schematic.

AI was used to guide me through the wiring process and learning how to make schematics

<img width="1015" height="617" alt="Screenshot 2026-11-20 211012" src="https://github.com/user-attachments/assets/9d437702-3625-4e83-b9e3-ed9ad65ae500" />

**Total time spent: 1h 3m**

# November 26th: began wiring the microcontroller.

I started to wire together the microcontroller pins to power and to the USB receptacle 
so it could deliver its signals/data
Will add resistors and additional components to complete the circuit

<img width="1162" height="671" alt="image" src="https://github.com/user-attachments/assets/de1d7a15-d69e-425f-80f5-8e2ab702dc8f" />

**Total time spent: 0h 32m**

# December 1st: finished my rough wiring schematic. 

I have completed the rough wiring for my sayodevice on my KiCad schematic
There are many errors, but hey, that's part of learning, you know.
Connected all my microcontroller pins and Hall effect switches
I will fix all the electrical errors and get started on the PCB schematic later

<img width="1417" height="870" alt="Screenshot 2026-12-01 193039" src="https://github.com/user-attachments/assets/2740fd36-8fed-4f1b-9539-e3d9cb5928a9" />

**Total time spent: 1h 6m**

# December 19th: finished and debugged my schematic, started PCB.

While finishing my wiring schematic, I learned how I can use net labels to connect pins 
much more cleanly. I replaced all wires with net labels on my schematic and finally got rid of the errors
I transferred my schematic into the PCB editor. Next session, I will debug and make my PCB nice and proper, 
and also add the magnetic switches, which I'm unsure how to add just yet, but I figure I can work that out somehow.

<img width="1091" height="893" alt="image" src="https://github.com/user-attachments/assets/38838ea3-ecf1-44df-9730-c71fdb2f7c75" />

<img width="1582" height="925" alt="Screenshot 2026-12-19 180724" src="https://github.com/user-attachments/assets/23295af2-6cdb-482f-bf4b-ac29fd3f9ad6" />

<img width="852" height="700" alt="image" src="https://github.com/user-attachments/assets/30988d03-a234-42c9-9ef6-18092d9cea8d" />

**Total time spent: 1h 57m**

# December 20th: began laying out my PCB, struggled a lot with routing tracks.

I got my general PCB layout finished, although I may tweak it a little bit.
Routing tracks is proving to be quite difficult for me, as some wires for power and delivering signals are too big
and won't fit into the pins, as it violates the design rule checker. I did learn that PCBs use vias to route tracks under other tracks, 
which was pretty cool. I figure if I can crack down on this part of the project, I will be smooth sailing because this is quite hard.

<img width="1353" height="903" alt="Screenshot 2026-12-20 175623" src="https://github.com/user-attachments/assets/72d76eca-0ca7-4691-978d-f2a03d953382" />

<img width="697" height="638" alt="Screenshot 2026-12-20 172823" src="https://github.com/user-attachments/assets/3fd9fc7f-05ea-45c6-adaf-72374ac123b9" />

<img width="1366" height="320" alt="Screenshot 2026-12-20 173756" src="https://github.com/user-attachments/assets/9c46afc7-0dcc-4746-8c8a-ae0a1d5c9267" />

**Total time spent: 2h 10m**

# December 22nd: Finished my PCB layout and got the routing working. 

I finally fixed all my tracks for my PCB. The problem was I was using too-large clearance values, and my tracks were a bit too thick
This caused a lot of overlap and wires not being able to fit in the microcontroller pins.
I was able to fix it by using more organized track paths (although they could still be better lol) and using thinner tracks
next day I will add the finishing touches and export it, where I will be able to work on firmware and 3d design soon.

I will be fully transparent (I have been using Gemini AI to mentor and guide me through schematic and PCB design.
I will most likely use it to help with firmware as well)

<img width="1298" height="888" alt="Screenshot 2026-12-22 122358" src="https://github.com/user-attachments/assets/51d76956-ffdc-4c86-8d81-cecd95681e6b" />

<img width="706" height="616" alt="Screenshot 2026-12-22 122345" src="https://github.com/user-attachments/assets/cfd2d8fb-5b04-415b-9bd9-ba70a6ea6c9f" />

<img width="1298" height="882" alt="Screenshot 2026-12-22 121211" src="https://github.com/user-attachments/assets/52310985-7760-4322-96e2-dfa08f9bf2ef" />

**Total time spent: 1h 38m**

# December 23rd: Added 3D model footprints to 3d viewer.

Today I added all the 3d models for all the footprints I used in my design. 
Finding the 3d models for the switches and the screen was kind of a pain, though
next day, I will make sure all the components on the board are aligned perfectly and ready to ship

<img width="1422" height="842" alt="image" src="https://github.com/user-attachments/assets/14c80dab-8be1-4d07-8781-39082f62c1b2" />

**Total time spent: 1h 3m**

# December 24th: finished lining up all my components and completed my 3d diagram. 

I finished the 3d models for my PCB and rechecked for any outstanding errors, as well as altering 
the positions of some of my components to be lined up and proper. I believe I am almost ready to submit my design

<img width="1335" height="726" alt="Screenshot 2026-12-25 115832" src="https://github.com/user-attachments/assets/61b3ad7c-8433-4d63-933d-8267f464edb2" />

<img width="1472" height="1003" alt="Screenshot 2026-12-25 145141" src="https://github.com/user-attachments/assets/0ed0852d-bed7-4b56-9eb6-301f82de7a55" />

<img width="1468" height="1006" alt="Screenshot 2026-12-25 145202" src="https://github.com/user-attachments/assets/3534de00-d887-4f68-9765-9b3a351f9eab" />

**Total time spent: 1h 12m**

