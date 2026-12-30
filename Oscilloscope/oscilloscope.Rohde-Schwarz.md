# Rohde & Schwarz

---

[How to use oscilloscope probes correctly – Precision in under 10 minutes Rohde & Schwarz](https://www.youtube.com/watch?v=6rvRfdmgZ7I&t=1s)  

# What is the meaning of the following statement? "probe compensation is used to match a scope's unit capacitance, ensuring an accurate frequency response."

Probe compensation is a quick adjustment you make to a standard `10× oscilloscope probe`
so its built-in capacitor matches the input capacitance of your specific scope channel, 
keeping fast edges and frequencies from getting distorted.

# Why it's needed

- The mismatch: 
A standard `10× probe` uses a `9 MΩ resistor in series with the signal` to divide voltage by 10. 
That resistance teams up with parasitic capacitance from the coax cable and the scope's input 
to form a low-pass filter—unless you balance it with a small compensation capacitor across the 9 MΩ resistor.

- The goal: 
Matching the RC time constants (voltage divider ratio equals capacitive divider ratio) 
cancels out frequency-dependent roll-off so low frequencies and high frequencies attenuate 
by the same 10× factor.

## What happens on screen

- Under-compensated: High frequencies lag behind, so a square wave looks rounded or slumped.
- Over-compensated: High frequencies overshoot, so a square wave shows sharp spikes or ringing at the corners.
- Properly compensated: Square waves stay flat on top with crisp, clean corners.

## How you actually do it

1. Clip the probe to the scope's square-wave compensation output (usually ~1 kHz).

2. Turn the tiny trimmer screw on the probe (or BNC housing) until the square wave looks flat with no overshoot or droop.

> Side note: 
"scope s unit capacitance" is just a slightly garbled phrasing for the scope channel's input capacitance—typically `around 10–25 pF`.

---