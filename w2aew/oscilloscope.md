# Oscilloscope

##  w2aew

[Basics and Tutorials on Scopes by w2aew](https://www.youtube.com/playlist?list=PL746BF38BC2E068E0)  
[#141: What is an Eye Pattern on an Oscilloscope - A Tutorial w2aew](https://www.youtube.com/watch?v=cL7QsELuv_M&t=18s)  

---

# How To Use an Oscilloscope by Keysight Labs

[How To Use an Oscilloscope by Keysight Labs](https://www.youtube.com/playlist?list=PLzHyxysSubUkxy-NiTf-jgL-7Fmb2jVT1)

---

# What is intersymbol interference (ISI)?

`Intersymbol interference (ISI)` is a form of signal distortion in communications 
where one symbol spreads out in time and overlaps with neighboring symbols, making it 
harder for a receiver to tell them apart. 

[1] (https://en.wikipedia.org/wiki/Intersymbol_interference), 
[2] (https://resources.l-p.com/glossary/intersymbol-interference-isi-in-digital-communication-explained), 
[3] (https://www.cambridge.org/core/books/theory-and-design-of-digital-communication-systems/
intersymbol-interference-and-equalization/7FC40B1FBCC2AD8E234892E3F92481BE)

Think of shouting two words quickly in a large, `echoey hall`—like a mountain valley in South Tyrol—
where the echo of the first word lingers into the second one. In digital transmission, a pulse 
representing a 1 or 0 can smear into the next time slot and cause decoding errors. 

[1] (https://resources.l-p.com/glossary/intersymbol-interference-isi-in-digital-communication-explained), 
[2] (https://en.wikipedia.org/wiki/Intersymbol_interference)

## What Causes It?

- Bandwidth limits: 
Cables, wireless channels, and filters have finite bandwidth, which smooths out sharp signal edges 
and stretches pulses over time. 

[1] (https://www.youtube.com/watch?v=zfF0R2yUn1k&vl=en), 
[2] (https://www.eeworldonline.com/what-is-intersymbol-interference-and-why-should-i-care-about-it/), 
[3] (https://www.cambridge.org/core/books/theory-and-design-of-digital-communication-systems/intersymbol-interference-and-equalization/7FC40B1FBCC2AD8E234892E3F92481BE), 
[4] (https://rahsoft.com/2024/12/31/understanding-inter-symbol-interference-isi-in-communication-systems/)

- Multipath propagation: 
In wireless links, signals can bounce off buildings, terrain, or obstacles 
and `arrive along multiple delayed paths ("echoes") that overlap with later symbols`. 

[1] (https://www.cambridge.org/core/books/theory-and-design-of-digital-communication-systems/intersymbol-interference-and-equalization/7FC40B1FBCC2AD8E234892E3F92481BE)

- Channel dispersion: 
In `wired or fiber-optic links`, different frequency components or light modes travel at 
slightly different speeds, blurring adjacent pulses. 

[1] (https://www.eeworldonline.com/what-is-intersymbol-interference-and-why-should-i-care-about-it/), 
[2] (https://lightera.com/n/understanding-fiber-optics-inter-symbol-interference-isi/)

## How Engineers Reduce It

- Pulse shaping: 
Designing transmit and receive filters (such as `Nyquist raised-cosine filters`) to keep 
signal overlap at zero at exact sampling moments.

- Equalization: 
Using filters at the transmitter or receiver to undo channel distortion and time spreading.

- Error-correcting codes: 
Adding redundancy so the receiver can detect and fix bit errors caused by interference. 

[1] (https://en.wikipedia.org/wiki/Intersymbol_interference), 
[2] (https://www.sciencedirect.com/topics/computer-science/intersymbol-interference), 
[3] (https://en.wikipedia.org/wiki/Nyquist_ISI_criterion), 
[4] (https://rahsoft.com/2024/12/31/understanding-inter-symbol-interference-isi-in-communication-systems/)

---

# How does the eye diagram in electronics work?

An eye diagram evaluates high-speed digital signal quality by overlaying many 
bit periods on top of one another to form a composite shape that resembles an 
open eye. 

Engineers use it to spot timing errors, voltage noise, and transmission distortions 
that cause bit errors. 

[1] (https://resources.altium.com/p/what-eye-diagram), 
[2] (https://www.digikey.it/en/maker/tutorials/2024/what-is-an-eye-diagram-in-electronics-and-what-is-it-used-for), 
[3] (https://www.protoexpress.com/blog/analyzing-eye-diagrams-for-signal-integrity-high-speed-pcbs/), 
[4] (https://m.c-light.com/news/details/What_Is_Eye_Diagram.html)

## How It Is Built

1. Capture a serial bitstream: 
An oscilloscope or simulation tool samples a high-speed digital signal over time. 

[1] (https://resources.altium.com/p/what-eye-diagram), 
[2] (https://www.youtube.com/watch?v=tZiKRfH2yZ4)

2. Trigger by the bit or symbol rate: 
The horizontal sweep aligns with the clock or symbol period 
(often spanning one or two unit intervals/bit periods). 

[1] (https://www.montana.edu/aolson/eele445/homework_labs/Tektronix_eyediagram.pdf), 
[2] (https://www.digikey.it/en/maker/tutorials/2024/what-is-an-eye-diagram-in-electronics-and-what-is-it-used-for), 
[3] (https://m.c-light.com/news/details/What_Is_Eye_Diagram.html)

3. Overlay repeated segments: 
Every rising edge, falling edge, steady high (1), and steady low (0) is stacked on the same plot. 

[1] (https://resources.altium.com/p/what-eye-diagram), 
[2] (https://www.digikey.it/en/maker/tutorials/2024/what-is-an-eye-diagram-in-electronics-and-what-is-it-used-for), 
[3] (https://m.c-light.com/news/details/What_Is_Eye_Diagram.html)

4. Reveal statistical variation: 
Instead of showing one sequence of bits, the stacked traces show where the signal 
consistently lands and where it drifts. 

[1] (https://m.c-light.com/news/details/What_Is_Eye_Diagram.html), 
[2] (https://www.youtube.com/watch?v=tZiKRfH2yZ4), 
[3] (https://www.scribd.com/document/342400676/Eye-Diagram-Anatomy)

## Axes and Key Features

- Vertical axis (voltage/amplitude): Shows signal levels and how cleanly transitions move between logic states.
- Horizontal axis (time/unit interval): Shows timing across bit periods and where a receiver should sample the signal.
- Eye height (vertical opening): Measures voltage margin; a taller opening means better resistance to noise and attenuation.
- Eye width (horizontal opening): Measures timing margin; a wider opening means better tolerance to timing jitter.
- Eye mask: A restricted "keep-out" zone placed inside the eye; traces entering the mask indicate a potential compliance failure. 

[1] (https://resources.altium.com/p/what-eye-diagram), 
[2] (https://www.youtube.com/watch?v=tZiKRfH2yZ4), 
[3] (https://www.digikey.it/en/maker/tutorials/2024/what-is-an-eye-diagram-in-electronics-and-what-is-it-used-for), 
[4] (https://www.protoexpress.com/blog/analyzing-eye-diagrams-for-signal-integrity-high-speed-pcbs/), 
[5] (https://www.fs.com/ca/glossary/eye-diagram-g241.html)

## Signal Problems It Exposes

- Jitter: Horizontal spreading of the crossing points caused by timing instability.
- Noise and crosstalk: Vertical thickening of the high and low rails or transition lines from electrical interference.
- Intersymbol interference (ISI) and channel loss: Slower edges, ringing, or a closing eye caused by bandwidth limits, reflections, or impedance mismatches. 

[1] (https://resources.altium.com/p/what-eye-diagram), 
[2] (https://www.youtube.com/watch?v=sKOUOU-hVEs), 
[3] (https://www.protoexpress.com/blog/analyzing-eye-diagrams-for-signal-integrity-high-speed-pcbs/), 
[4] (https://www.fs.com/ca/glossary/eye-diagram-g241.html), 
[5] (https://www.teledynelecroy.com/oscilloscope/blog/usb-serial-decode-software-usb-eye/)

For hands-on walkthroughs, DigiKey covers eye diagram basics and Keysight details measurement settings. 
[1] (https://helpfiles.keysight.com/csg/N1930xB/Analyzing/Analyzing_Data_using_Eye_Diagrams.html), 
[2] (https://www.digikey.it/en/maker/tutorials/2024/what-is-an-eye-diagram-in-electronics-and-what-is-it-used-for)


> Refs:

[USB 2.0 Signal Integrity — Common Mode Noise, ESD Protection, Eye Diagrams & Component Selection Tech Explorations](https://www.youtube.com/watch?v=xQ76F06EhfU&t=741s)

[#141: What is an Eye Pattern on an Oscilloscope - A Tutorial w2aew](https://www.youtube.com/watch?v=cL7QsELuv_M&t=18s)  

[What is an eye diagram? Texas Instruments](https://www.youtube.com/watch?v=tZiKRfH2yZ4)  

[How to Set Up an Eye Diagram on an Oscilloscope - Scopes University - (S1E3) Keysight Labs](https://www.youtube.com/watch?v=mnugUjaMN70&t=1s)

---

# What is the Holdoff in an oscilloscope?

`Trigger holdoff (or simply holdoff)` is a setting on an oscilloscope that 
temporarily disables the trigger circuit for a set period or until a specific 
condition is met, after a valid trigger occurs. 

Once the holdoff period ends, the oscilloscope re-arms and waits for the next qualifying trigger event. 

[1] (https://www.tek.com/en/blog/trigger-tips-holdoff-control), 
[2] (https://blog.teledynelecroy.com/2013/12/back-to-basics-trigger-holdoff.html), 
[3] (https://www.ni.com/docs/en-US/bundle/ni-scope/page/trigger-holdoff.html), 
[4] (https://www.eeworldonline.com/difference-hold-off-control-delayed-sweep/), 
[5] (https://helpfiles.keysight.com/csg/89600B/Webhelp/Subsystems/gui/content/input_trigger_holdoff.htm)

## How It Works

- Ignores premature triggers: 
During the holdoff window, candidate trigger events are ignored so the scope does not re-trigger too early. 

[1] (https://www.tek.com/en/blog/trigger-tips-holdoff-control), 
[2] (https://www.ni.com/docs/en-US/bundle/ni-scope/page/trigger-holdoff.html)

- Requires a new event: 
Expiration of the holdoff time alone does not trigger an acquisition; 
a new valid trigger event must still occur afterward. 

[1] (https://www.eeworldonline.com/difference-hold-off-control-delayed-sweep/), 
[2] (https://blog.teledynelecroy.com/2013/12/back-to-basics-trigger-holdoff.html)

- Variants: 
Depending on the instrument, holdoff may use a fixed time interval (conventional holdoff) 
or require the signal to stay below or above a level for longer than the holdoff period. 

[1] (https://helpfiles.keysight.com/csg/89600B/Webhelp/Subsystems/gui/content/input_trigger_holdoff.htm), 
[2] (https://patents.google.com/patent/US4704691A/en)

## Common Usage Examples

- Packetized or bursty signals: 
Helps synchronize acquisitions on data bursts (such as SPI, I2C, Bluetooth, Zigbee, WLAN, or cellular packets) 
by re-arming during the quiet gap between bursts. 

[1] (https://www.tek.com/en/blog/trigger-tips-holdoff-control), 
[2] (https://www.youtube.com/watch?v=zZk17E4NfOo)

- Complex or repeating waveforms with false re-triggers: 
Prevents unstable, overlapped traces when a waveform contains multiple edges or noise spikes that look like valid triggers. 

[1] (https://www.tek.com/en/blog/trigger-tips-holdoff-control), 
[2] (https://www.keysight.com/us/en/assets/6123-1891/lessons/0101OscilloscopeTriggeringFundamentals005TriggerHoldoff.html), 
[3] (https://www.eeworldonline.com/difference-hold-off-control-delayed-sweep/)

- Memory efficiency on digitizers: 
Avoids triggering on unwanted sections of a waveform when captures are spaced a known time apart. 

[1] (https://www.ni.com/docs/en-US/bundle/ni-scope/page/trigger-holdoff.html)

## Related Terms and Synonyms

- Trigger holdoff / Hold-off
- Trigger lockout or trigger re-arm delay (descriptive equivalents in sweep/acquisition control)

> Note: 
Holdoff is distinct from trigger delay or delayed sweep, which shifts when the capture or 
sweep starts relative to a trigger rather than blocking re-triggers. For a walkthrough of 
how this works in practice, see Tektronix or Teledyne LeCroy. 

[1] (https://www.tek.com/en/blog/trigger-tips-holdoff-control), 
[2] (https://blog.teledynelecroy.com/2013/12/back-to-basics-trigger-holdoff.html), 
[3] (https://patents.google.com/patent/US4704691A/en), 
[4] (https://www.ni.com/docs/en-US/bundle/ni-scope/page/trigger-holdoff.html), 
[5] (https://www.eeworldonline.com/difference-hold-off-control-delayed-sweep/),
[6] (https://helpfiles.keysight.com/csg/89600B/Webhelp/Subsystems/gui/content/input_trigger_holdoff.htm)

---

#  What is a clock recovery circuit?

[What is clock and data recovery? - Texas Instruments](https://www.ti.com/en-us/design-development/educational-resources/video/6195321713001)  

[What is clock and data recovery? - Texas Instruments - YouTube](https://www.youtube.com/watch?v=d04EdAC223U)

A clock recovery circuit extracts a timing (clock) signal directly from an incoming serial data stream 
when no separate clock wire or signal is sent alongside the data. It matches the data's bit rate and phase 
so a receiver knows the exact moment to sample each incoming "1" or "0". 

[1] (https://en.wikipedia.org/wiki/Clock_recovery), 
[2] (https://www.sciencedirect.com/topics/engineering/clock-recovery-circuit), 
[3] (http://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_3_2026.pdf), 
[4] (https://resources.l-p.com/glossary/clock-and-data-recovery-in-modern-communication-systems)

## How It Works

Most clock recovery circuits rely on transitions (changes from 0 to 1 or 1 to 0) in the data stream 
to stay locked onto the timing: 

[1] (https://www.sciencedirect.com/topics/engineering/clock-recovery-circuit), 
[2] (https://en.wikipedia.org/wiki/Clock_recovery)

- Phase-Locked Loop (PLL): 
The most common approach uses a phase detector to compare data transitions against 
an internal oscillator (like a VCO), filtering the error to keep the recovered clock 
aligned with the data rate and phase. 

[1] (http://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_3_2026.pdf), 
[2] (https://en.wikipedia.org/wiki/Clock_recovery), 
[3] (https://www.tek.com/en/documents/primer/clock-recovery-primer-part-1)

- Oversampling / Digital Methods: 
High-speed logic samples the incoming data using a much faster clock or 
resets a counter on signal transitions to estimate timing without an analog PLL. 

[1] (https://en.wikipedia.org/wiki/Clock_recovery), 
[2] (https://patents.google.com/patent/US4740998A/en)

- Encoding Support: 
Because long runs without transitions make timing harder to track, 
serial links often use encodings (such as `8b/10b or Manchester`) 
or limit consecutive identical bits. 

[1] (https://en.wikipedia.org/wiki/Clock_recovery)

## Common Uses

You'll find clock recovery inside almost any high-speed serial link 
where running a separate clock line is impractical or prone to skew: 

[1] (https://web.stanford.edu/class/archive/ee/ee371/ee371.1066/lectures/Old/Older/lect_17_CDR_2up.pdf), 
[2] (https://en.wikipedia.org/wiki/Clock_recovery), [3] (https://www.allaboutcircuits.com/technical-articles/
introduction-to-clock-and-data-recovery/)

- High-speed interconnects and networking: 
`SerDes lanes, PCIe, USB, Ethernet, and fiber-optic receivers` (often paired with data retiming 
as Clock and Data Recovery, or CDR). 

[1] (https://www.ti.com/content/dam/videos/external-videos/ja-jp/7/3816841626001/6195321713001.mp4/subassets/what_is_clock_and_data_recovery.pdf)

- Storage and telecommunications: 
Hard drives/SSDs, wireless and RF receivers (where the analog counterpart is called carrier recovery), 
and digital broadcast links. [1] (https://en.wikipedia.org/wiki/Clock_recovery)

## Related Terms & Synonyms

- Clock and Data Recovery (CDR): 
The broader circuit that both recovers the clock and uses it to sample/retime the incoming data bits.

- Timing recovery / Symbol timing recovery: 
Common terms in digital communications and signal processing for extracting symbol or bit timing from a received stream.

- Carrier recovery: 
The analogous process in analog/RF communications that recovers a reference carrier wave 
from a modulated signal. 

- Retimers

[1] (https://en.wikipedia.org/wiki/Clock_recovery), 
[2] (https://www.ti.com/content/dam/videos/external-videos/ja-jp/7/3816841626001/6195321713001.mp4/subassets/what_is_clock_and_data_recovery.pdf), 
[3] (https://resources.l-p.com/glossary/clock-and-data-recovery-in-modern-communication-systems)

---

# What are retimers in electronics?

In electronics, a retimer is a mixed-signal semiconductor chip that reconstructs 
a degraded high-speed digital signal into a fresh, clean copy so data can travel 
farther without errors. 

Unlike a simpler amplifier that just boosts whatever arrives, a retimer extracts 
the embedded clock and recovers the data, then retransmits a brand-new signal using a clean clock. 

[1] (https://wwww.kandou.com/matterhorn/2024-06-05-what-is-a-retimer/), 
[2] (https://www.asteralabs.com/resources/blog/pci-express-retimers-vs-redrivers-an-eye-popping-difference/), 
[3] (https://ayarlabs.com/glossary/retimer/), [4] (https://650group.com/explainers-650-group/what-is-a-retimer/)

## How It Works

- `Clock and Data Recovery (CDR)`: 
Pulls timing and data out of a weakened, noisy signal and applies filtering to cut down jitter. 

[1] (https://www.asteralabs.com/resources/blog/pci-express-retimers-vs-redrivers-an-eye-popping-difference/), 
[2] (https://www.youtube.com/watch?v=7MzRMNBpfa0)

- Equalization: 
Uses circuits like equalizers and transmit drivers to offset signal loss, noise, and crosstalk 
along circuit board traces or cables. 

[1] (https://www.asteralabs.com/resources/blog/pci-express-retimers-vs-redrivers-an-eye-popping-difference/), 
[2] (https://www.youtube.com/watch?v=7MzRMNBpfa0)

- Protocol Awareness: 
Actively participates in link communication (such as negotiating link speeds, 
equalization, or states in PCIe) rather than acting as a passive pass-through. 

[1] (https://www.asteralabs.com/resources/blog/pci-express-retimers-vs-redrivers-an-eye-popping-difference/), 
[2] (https://pcisig.com/what-are-retimers-and-when-are-they-needed), 
[3] (https://www.youtube.com/watch?v=7MzRMNBpfa0)

## Common Uses

- PCI Express (PCIe) and CXL: 
Extends signal reach across motherboards, add-in cards, and servers—especially at high speeds like PCIe 4.0 and 5.0.

- Display and High-Speed Cables: 
Cleans up signals over longer runs for interfaces like HDMI and USB Type-C.

- Data Centers and Storage: 
Keeps high-speed links reliable across servers, storage arrays, and optical modules. 

[1] (https://wwww.kandou.com/matterhorn/2024-06-05-what-is-a-retimer/), 
[2] (https://pcisig.com/what-are-retimers-and-when-are-they-needed), 
[3] (https://www.amazon.com/NB7N621M-Retimer-Driver-Mainboard-Replacement/dp/B0D6Z53PZ7), 
[4] (https://www.ti.com/lit/pdf/sszta78), 
[5] (https://650group.com/explainers-650-group/what-is-a-retimer/), [6] (https://www.ti.com/lit/SSZTAQ5)

## Retimers vs. Related Terms

- Redriver: 
A simpler signal conditioner that equalizes and amplifies an incoming signal 
(including some noise or jitter) without full clock/data reconstruction. 

[1] (https://www.asteralabs.com/resources/blog/pci-express-retimers-vs-redrivers-an-eye-popping-difference/), 
[2] (https://www.ti.com/lit/pdf/sszta78), 
[3] (https://650group.com/explainers-650-group/what-is-a-retimer/)

- Signal Conditioner / Repeater: 
Broad umbrella terms often used in electronics for chips—including both retimers and redrivers—
that clean up or extend signals across a channel. 

[1] (https://www.ti.com/lit/SSZTAQ5), 
[2] (https://www.ti.com/lit/pdf/sszta78)

---