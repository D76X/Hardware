# Hardware Design With AI Co-Pilot



---

EP-3
Project setup & Power+MCU circuit design
EP-4
INPUT/OUTPUT circuit
EP-5
Schematic review & Footprint assignment

---



---

## EP-2 : Features, Working & Design Planning

[Hardware Design With AI Co-Pilot | EP-2 : Features & Design Plan | Ampnics](https://www.youtube.com/watch?v=ZCfjKgXZC-I)   

## Features

- LED & Sound Feedback
- Push Buttons for manual operation
- Real time clock (RTC)
- Remote Control (Gen-Al or Cloud)
- On board PWR Supply
- USB Port for Programming & Debugging

## Block Diagram of the design

1. Power Supply: 

- the PCB needs stable power 
- use an AC to DC converter to bring down the mains voltage to a safe DC level
- the safe DC level feeds into the Power Supply Block (PSB) that distributes regulated voltage to the other parts of the PCB
- A Low Dropout (LDO) regulator compoment is used to supply with power all the sensitive components such as the Microcontroller, the RTC anD the switches.

---

2. AC to DC converter

- brings down the mains voltage to a safe DC level
- the safe DC level output of the AC-DC converter is used as input of a DC Power Block to generate a regulated DC voltage to distribute to the rest of the board 

---

3. LDO [Low-Dropout Regulator]

- the safe DC level output of the AC-DC converter is also fed into a LDO to generate at its output a
noise-free DC level used to power noise-sensitove components suche as RTC, switches, some FPGA, 
some Microcontrollers, etc.  

---

4. INPUT Devices

- RTC
- switches

---

5. Processing Unit

This is normally a microcontroller or an FPGA.

[Hardware Design With AI Co-Pilot | EP-5 : Schematic Review & Footprint | Ampnics Ampnics](https://www.youtube.com/watch?v=g14nOuirc1c)  

---

6. OUTPUT Device

- Buzzer
- LEDs (LED Arrays)
- LCD Display
- Relays


---

## EP-1 : Introduction & Setup

[Hardware Design With AI Co-Pilot | EP-1 : Intro & Setup | Ampnics](https://www.youtube.com/watch?v=z6l4urOoXyE)  

---

# EP-6: Mechanical design & component placement

[Hardware Design With AI Co-Pilot | EP-6 : Board outline & Component placement | Ampnics](https://www.youtube.com/watch?v=qOU23NVi12E)  

---

# EP-7: Track Designing & Silkscreen labelling

[Hardware Design With AI Co-Pilot | EP-7 : USB, I2C & GPIO tracks designing | Ampnics](https://www.youtube.com/watch?v=7tiu6dTseCc&t=1s)   


---

# EP-8 Dseign checks & Manufacturing Preparation

[Hardware Design With AI Co-Pilot | EP-8 : ERC, DRC, BOM and Gerber File | Ampnics](https://www.youtube.com/watch?v=R1q_x9aNpcQ)  

---

# EP-9 Last minute checkup, PCB ordering & Hardware Testing

[Hardware Design With AI Co-Pilot | EP-9 : PCB Ordering & Hardware Testing | Ampnics](https://www.youtube.com/watch?v=_K-F-xFSYas)  

---

EP-10
Firmware development, Final Demonstration & Project Sharing

---

