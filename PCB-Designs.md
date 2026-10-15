This page contains an overview of our PCB design.

**Note**
: *Version x.A* is the measurement board type with two circulators and *Version x.B* is a finalized version of the board design to connect to an antenna, or have one embedded.

---
## Version 0
![REV0 PCB](https://github.com/bwulfson/5.8GHz-Circulator-PCB/blob/master/docs/images/PCBFrontPage.png)
### Goals
- Get a feel for software(s)
- Put simulation and calculation data in a real design
- Get information about layout and trace width relative to PCB physcal dimensions
### Features
- SMA Connector
  - Can connect to various antennas
- JST Connector for power pins
  - Was thinking at first we can power this with 4x AA for a 6V system
  - This particular connector limits the chances of reverse polarity
### Detailed Failure Experiences
- N/A, Not physcially tested
### Improvement Areas
- Ground pour setup is not ideal
  - Need to fix the footprint files for Circulator and Amplifier to connect the middle pads correctly. 
    - The circulator bottom pad doesnt need to be connected to ground, but should have thermal vias 
    - The Amplifier pad needs to be connected to the next ground layer. Ideally the ground pour can snake around some of the pins like in the datasheet example layout
  - Need to add pi-network impedance match pads near port 1 of the circulator closest to the amplifier. Need a way to finely tune the impedance match to minimize oscillation and feedback loops
  - Need to investigate the phase relationship between in/out signals from the RF Port. The trace lengths explored in this design may not be ideal. 
---
## Version 1.A - Measurement Board
### Goals and Features 
- Develop and fabricate a measurement board with two circulators
  - The second circulator splits the signal so the VNA can have a TX and RX port. Without it, theres no way to attach two probes to one RF port. 
- Finalize some transmission line dimensions so that we can use the board to finely tune the impedance match on the antenna side
- Pi-network pads (possibly in the middle?) between the two circulators for benchtop measurement and tuning.
- Minimize attenuation with the FR4 substrate
- Obtain real lab measurements
### Detailed Failure Experiences
### Improvement Areas
---
## Version 1.B
### Goals and Features
- Similar to the measurement board, but instead of the second circulator put the antenna. 
- As of 10/14/2026, the preference is to use a microstrip trace style antenna
- Keep the pi-network pads (again, in the middle?) on the RF port line so we have some handles to manipulate the line impedance (**CRITICAL**)
### Detailed Failure Experiences
### Improvement Areas