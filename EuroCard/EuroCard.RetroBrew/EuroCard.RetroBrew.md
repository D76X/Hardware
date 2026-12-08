# RetroBrew Computers 

[RetroBrew Computers - Wiki](https://retrobrewcomputers.org/doku.php)

RetroBrew Computers uses the `Europe Card Bus (ECB)` on a 
`DIN 41612 Type C connector (3U Eurocard, 100 mm × 160 mm)`. 

While Kontron's original Z80 design used only the outer A and C rows (64 pins) 
and left row B open, RetroBrew expanded the bus to use all three rows (A, B, C — 96 pins) 
for 16-bit and wider CPUs (such as the 80C188, 68000/68030, and 80386EX) and extra interrupts. 

[1] (https://en.wikipedia.org/wiki/Europe_Card_Bus), 
[2] (https://www.retrobrewcomputers.org/doku.php?id=boards:ecb:start), 
[3] (https://www.retrobrewcomputers.org/doku.php?id=boards:ecb:backplane-3:start), [4] (https://allpinouts.org/pinouts/connectors/buses/ecb-bus/)

## Common 8-Bit Core (Rows A & C)

Standard 8-bit ECB cards (like the SBC V2 Z80) rely on rows A and C (+5V power and GND on pins 1 and 32): [1] (https://www.retrobrewcomputers.org/doku.php?id=boards:ecb:start), [2] (https://allpinouts.org/pinouts/connectors/buses/ecb-bus/), [3] (https://old.pinouts.ru/Slots/ecbbus_pinout.shtml)

• Power & Ground: a1 (+5V), c1 (+5V), a32 (GND), c32 (GND). [1] (https://old.pinouts.ru/Slots/ecbbus_pinout.shtml)

• Data Bus (D0–D7): c2 (D0), c14 (D1), c4 (D2), a4 (D3), a5 (D4), a2 (D5), a3 (D6), c3 (D7). [1] (https://old.pinouts.ru/Slots/ecbbus_pinout.shtml)
• Address Bus (A0–A15): c5 (A0), c7 (A1), a6 (A2), c6 (A3), a7 (A4), a8 (A5), a9 (A6), c9 (A7), c8 (A8), a30 (A9), c18 (A10), c17 (A11), c27 (A12), a29 (A13), a18 (A14), c28 (A15). [1] (https://old.pinouts.ru/Slots/ecbbus_pinout.shtml)
• Z80 / Control & Interrupts: a10 (/WAIT), a11 (/BUSRQ), c11 (IEI), c16 (IEO), a20 (/M1), c20 (/NMI), c21 (/INT), c22 (/WR), c24 (/RD), c25 (/HALT), a27 (/IORQ), a28 (/RFSH), c30 (/MREQ), c31 (/RESET), a31 (/BUSAK). [1] (https://allpinouts.org/pinouts/connectors/buses/ecb-bus/), [2] (https://old.pinouts.ru/Slots/ecbbus_pinout.shtml)

RetroBrew & 16-Bit Extensions (Row B & Special Pins)

RetroBrew added definitions on row B and repurposed certain pins depending on the CPU family and card revision: [1] (https://www.retrobrewcomputers.org/doku.php?id=boards:ecb:start)
• Row B Signals: Commonly used for upper data lines (D8–D15 on b6–b13), extended address lines (A20–A23 on b2–b5), vectored interrupts (IRQ0–IRQ7 on b14–b21), and 16-bit/bus-control strobes (IOWR, IORC, MRDC, MWRC, DS0, DS1, OFF, LOCK), with b1 (+5V) and b32 (GND). [1] (https://www.retrobrewcomputers.org/doku.php?id=boards:ecb:start), [2] (https://old.pinouts.ru/Slots/ecbbus_pinout.shtml)
• Reset Convention Note: Early RetroBrew SBC v1 boards swapped RESET (c31) and RESOUT (c26) compared to Kontron's convention, so many RetroBrew boards include a 3-pin jumper header to select the reset signal routing. [1] (https://www.retrobrewcomputers.org/doku.php?id=boards:ecb:start)
• Daisy-Chain Signals: Interrupt (/IEI, /IEO) and DMA (/BAI, /BAO) daisy-chains may require jumpers on the backplane if you use boards like the Zilog Peripherals card. [1] (https://www.retrobrewcomputers.org/doku.php?id=boards:ecb:backplane-3:start)
Check the RetroBrew Computers ECB Wiki for exact per-board signal assignments, since specific CPU and I/O cards use project-specific or extended pins. [1] (https://www.retrobrewcomputers.org/doku.php?id=boards:ecb:start), [2] (https://retrobrewcomputers.org/n8vem-pbwiki-archive/0/35845334/48860558/47938122/index.htm)

---