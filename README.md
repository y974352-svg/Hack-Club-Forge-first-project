# Hack-Club-Forge-first-project
Log progress on the HE macropad project on Forge

[SayoDevice-B_Cu.zip](https://github.com/user-attachments/files/36904787/SayoDevice-B_Cu.zip)

<img width="1358" height="906" alt="image" src="https://github.com/user-attachments/assets/ea6bfb45-7bf2-4d08-bf8e-782b2972be19" />

<img width="1297" height="912" alt="image" src="https://github.com/user-attachments/assets/4b96563a-ca74-494a-b6a9-9e151f5f1ee4" />

<img width="1225" height="783" alt="image" src="https://github.com/user-attachments/assets/af3a1719-61fc-455e-aa69-0ab375ac2746" />

Welcome to my project! I started this back in November as a fun little side task I could do to keep myself occupied and learn new skills. My project is a macropad which has 3 keys, 2 boot buttons, a rotary encoder, and an OLED screen. I got the inspiration from the Sayodevice. Initially, I wanted to make one because I was obsessed with the game Geometry Dash and wanted a good input device. However, this device can be used for much more. The 3 keys can be programmed to do certain shortcuts like restarting, opening a new tab/window, and copy-pasting. The rotary encoder is also helpful for making things like adjusting brightness and volume very easy.

## Bill of Materials

| Designator | Part / Value | Footprint / Package | Qty | Link |
| :--- | :--- | :--- | :---: | :--- |
| C1, C2, C3, C4, C5, C6, C8 | 100nF Capacitor (`CC0603KRX7R9BB104`) | 0603 | 7 | [LCSC](https://lcsc.com) |
| J1 | 1x04 Pin Header (2.54mm Vertical) | Through-Hole | 1 | [LCSC](https://lcsc.com) |
| LDO1 | 3.3V Voltage Regulator (`ME6211C33M5G-N`) | SOT-23-5 | 1 | [LCSC](https://lcsc.com) |
| R3, R9 | 5.1kΩ Resistor (USB-C CC) | 0603 | 2 | [LCSC](https://lcsc.com) |
| R4, R5 | 4.7kΩ Resistor (I2C Pull-up) | 0603 | 2 | [LCSC](https://lcsc.com) |
| R8 | 10kΩ Resistor | 0603 | 1 | [LCSC](https://lcsc.com) |
| SW_MX1–SW_MX3 | Hall Effect Magnetic Switches | Cherry MX 1.00u PCB | 3 | [AliExpress](https://aliexpress.com) |
| SW2, SW4 | SMD Tactile Push Button (`TS-1187A-B-A-B`) | SMD 4-Pin (5.1x5.1mm) | 2 | [LCSC](https://lcsc.com) |
| SW3 | Rotary Encoder (`EC11E09204A4`) | Through-Hole EC11 | 1 | [LCSC](https://lcsc.com) |
| U1 | RISC-V Microcontroller (`CH32V307WCU6`) | QFN-68 (8x8mm) | 1 | [LCSC](https://lcsc.com) |
| U2, U3, U4 | Linear Hall Effect Sensor (`AH49ENTR-G1`) | SOT-23-3 | 3 | [LCSC](https://lcsc.com) |
| U5 | 0.91" 128x32 I2C OLED Display (`ER-OLEDM0.91-1`) | 4-Pin I2C Module | 1 | [AliExpress](https://aliexpress.com) |
| USB1 | USB-C 16-Pin Receptacle (`TYPE-C-31-M-12` / `16PIN-2MD-073`) | USB-C SMD | 1 | [LCSC](https://lcsc.com) |
