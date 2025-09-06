# EXP02--Design-Implementation-of-Full-Custom-2-1-MUX-using-Cadence-EDA-Tools..
## NAGA PRAJITH N (212223060178)

## Aim
The aim is to design and simulate a full custom 2:1 multiplexer (MUX) using Cadence EDA tools, ensuring accurate logic operation through waveform analysis and verification.

## Tools Required
### Cadence EDA Suite
~~~
Virtuoso Schematic Editor (for circuit design)
Spectre Simulator (for circuit simulation)
~~~
### Process Design Kit (PDK)
~~~
CMOS technology library (e.g., 180nm, 45nm node)
~~~
### Computer System
~~~
Minimum 4GB RAM and a multi-core processor
~~~
## Procedure
### 1. Launch Cadence Virtuoso Environment
~~~
Open the Cadence Virtuoso tool and set up the working library.
Create a new schematic cell view for the 2:1 MUX design.
~~~
### 2. Schematic Design
~~~
Select NMOS and PMOS transistors from the library.
Implement the following logic equation for the 2:1 MUX output:
Y = (A · S′) + (B · S)
Connect the respective transistors to form the desired logic.
Assign input voltage sources for control signal (S) and data inputs (A and B).
~~~
### 3. Simulation
~~~
Verify the schematic design for connection errors.
Launch the Analog Design Environment (ADE).
Configure transient analysis to observe switching behavior.
Set simulation parameters such as voltage levels, sweep range, and step size.
Use Spectre simulator to perform the analysis.
~~~
### 4. Waveform Analysis
~~~
Observe the output waveform to ensure correct MUX functionality.
Confirm that the output reflects the selected input (A or B) based on the control signal (S).
~~~
## Circuit Diagram
### 1. 2:1 MUX USING CMOS
<img width="850" height="569" alt="image" src="https://github.com/user-attachments/assets/6c14109c-10f5-49e3-9d3f-1526e0b421d0" />

### 2. Schematic of Full Custom 2:1 MUX
<img width="1043" height="536" alt="image" src="https://github.com/user-attachments/assets/73be64f1-729c-4a8d-9bd4-6746d441bf03" />

## Output
<img width="1571" height="805" alt="image" src="https://github.com/user-attachments/assets/a34e1bff-44c7-4484-96bf-e65b2b517df0" />

## Results
~~~
Successfully designed the full custom 2:1 MUX schematic using Cadence EDA tools.
The simulation results verified the correct MUX functionality, where the output accurately followed the selected input based on the control signal.
~~~
