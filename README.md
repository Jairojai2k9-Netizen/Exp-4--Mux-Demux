
# EXP-4-Mux-Demux

## EXPERIMENT 4
### DESIGN AND VERIFICATION OF 2:1 MULTIPLEXER AND 1:2 DEMULTIPLEXER

## Aim

To implement a 2:1 Multiplexer and a 1:2 Demultiplexer using Verilog HDL and validate their operation through simulation.

## Theory / Overview

A Multiplexer is a digital circuit that chooses one input from multiple data sources and transfers the selected input to a single output. In a 2:1 MUX, the selection is controlled by a single select line S.

A Demultiplexer performs the opposite operation. It accepts one data input and directs it to one of the available output lines depending on the select signal. A 1:2 DEMUX consists of one data input and two outputs.

## Boolean Expressions

### 2:1 Multiplexer

- Y = S'.A + S.B

### 1:2 Demultiplexer

- Y0 = S'.D
- Y1 = S.D

## Files Used

| File Name | Purpose |
|---|---|
| mux_demux.v | Contains the MUX and DEMUX design modules |
| mux_demux_tb.v | Applies test inputs and generates simulation data |
| mux_demux.vcd | Stores the simulation waveforms |

## Design / RTL Program

## Testbench Program

## Truth Table

### 2:1 Multiplexer

The output Y follows the selected input according to the select line S.

<img width="573" height="154" alt="MUX Truth Table" src="https://github.com/user-attachments/assets/96dd3fa2-7747-402d-b88f-17c11e28fcbb" />

### 1:2 Demultiplexer

The input D is transferred to the output selected by S, while the other output remains LOW.

<img width="583" height="90" alt="DEMUX Truth Table" src="https://github.com/user-attachments/assets/4bc21b52-1db5-4302-afab-ebb0b9d5a74b" />

## Simulation Procedure

### STEP 1 – Open Terminal

Start the Linux terminal and navigate to the folder containing the experiment files.

### STEP 2 – Set Up Synopsys Environment

Load the required tools using:

```bash
source /synopsys/start.sh
```

### STEP 3 – Compile the Verilog Design

Execute the following VCS command:

```bash
vcs mux_demux.v mux_demux_tb.v -full64
```

After successful compilation, an executable named `simv` will be generated.

### STEP 4 – Execute the Simulation

Run the simulation using:

```bash
./simv
```

The terminal displays the input values and their corresponding outputs Y, Y0 and Y1.

The waveform data is saved in:

`mux_demux.vcd`

### STEP 5 – Launch DVE

Start the waveform viewer:

```bash
dve -full64 &
```

The DVE graphical interface will appear.

## DVE Waveform Verification

Perform the following checks in the DVE environment:

1. Expand and open the testbench hierarchy.
2. Identify the signals A, B, S, Y, D, Y0 and Y1.
3. Add the required signals to the waveform window.
4. Execute the simulation and observe the signal transitions.
5. Check that the MUX output follows A when S = 0.
6. Verify that the MUX output follows B when S = 1.
7. Confirm that the DEMUX sends D to Y0 when S = 0.
8. Check that the DEMUX sends D to Y1 when S = 1.
9. Ensure that the two DEMUX outputs are never simultaneously HIGH.

Compare the waveform results with the respective truth tables.

## Expected Result

The 2:1 Multiplexer and 1:2 Demultiplexer are implemented using Verilog HDL with the following expressions:

- MUX: Y = S'.A + S.B
- DEMUX: Y0 = S'.D
- DEMUX: Y1 = S.D

The circuits are expected to operate according to their select inputs. Their functionality is checked through VCS simulation and DVE waveform verification.

## OUTPUT

## Viva-Voce Questions

1. What is the main application of a Multiplexer in digital systems?
2. What happens to an unselected input in a Multiplexer?
3. How does a select line control data transmission?
4. What is meant by data distribution in a Demultiplexer?
5. Can a Demultiplexer be used as a decoder?
6. How many data inputs are present in a 2:1 MUX?
7. What is the relationship between the number of inputs and select lines in a MUX?
8. What happens when the select input changes during operation?
9. Which type of circuit is a Multiplexer: combinational or sequential?
10. Can multiple Multiplexers be connected to construct a larger MUX?
11. What is the main difference between a decoder and a Demultiplexer?
12. Why are Multiplexers useful in communication systems?
13. What is the role of data input D in a DEMUX?
14. How can a MUX be used to implement Boolean functions?

## Result

Thus, the 2:1 Multiplexer and 1:2 Demultiplexer were successfully designed and implemented using Verilog HDL. Their operation was simulated using Synopsys VCS and verified through waveform analysis in Synopsys DVE.


