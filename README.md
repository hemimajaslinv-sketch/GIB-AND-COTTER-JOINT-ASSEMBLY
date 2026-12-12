## Experiment 6: Gib and Cotter Joint
## 1. Aim
To study the construction and function of a gib and cotter joint from its drawing.
To identify the parts and their proportions, which are given as multiples of the rod diameter D.
To calculate the design load of the joint by checking each failure mode: tension of the rod and socket at the slot, shear of the rod and socket ends, and crushing of the rod and socket by the cotter.
To compare the calculated design load with a load measured in a tensile test, if one is carried out.
## 2. Apparatus

Hardware

Gib and cotter joint assembly: socket (with slot), rod (with slot), gib, and cotter
Universal Testing Machine (UTM) with tensile grips and a load cell (for the optional test)
Vernier caliper (0.02 mm least count) and micrometer (0.01 mm)
Steel rule and a hammer with a soft-faced drift (to drive the cotter)

Software

Python 3.8 or later (standard library only)
Git and GitHub for version control

Components (from the drawing)

Component	Material	Qty
Rod (with rectangular slot)	Mild steel	1
Socket (with rectangular slot)	Mild steel	1
Gib	Mild steel	1
Cotter (tapered 1:30)	Mild steel	1

The drawing gives no absolute dimensions, and the material is not stated in the figure. The materials above are typical for this joint. Confirm them with your instructor.

## 3. Theory

A gib and cotter joint connects two rods in axial tension. The rod end and the socket end each have a rectangular slot across the axis. The cotter, a flat tapered wedge (1:30), passes through both slots. The gib, a U-shaped strip, sits between the cotter and the socket (or rod) so that the cotter bears on the gib, not directly on the socket. Driving the cotter in pulls the two parts together and locks them. The gib protects the socket from wear and makes the joint easier to adjust and dismantle.

The drawing gives all dimensions in multiples of D (the rod diameter). The proportions read from the drawing are:
![Uploading image.png…]()


Dimension	Ratio to D	Value for D = 40 mm
Rod diameter, d	1.0 D	40 mm
Socket outer diameter, D_o	2.0 D	80 mm
Cotter width, b	1.0 D	40 mm
Cotter thickness, t	0.3 D	12 mm
Socket end beyond slot, a₁	0.4 D	16 mm
Rod end beyond slot, a₂	0.5 D	20 mm
Cotter length	4.0 D	160 mm

The joint has six failure modes. The design load is the smallest of their capacities.

Failure mode	Formula	Terms
Rod in tension at slot	P = σt × [(π/4)d² − b·t]	d = D, b = D, t = 0.3D
Socket in tension at slot	P = σt × [(π/4)(D_o² − d²) − b·t]	D_o = 2D
Rod end in shear	P = 2 × a₂ × d × τ	a₂ = 0.5D
Socket end in shear	P = 2 × a₁ × d × τ	a₁ = 0.4D
Rod crushing by cotter	P = σc × d × t	
Socket crushing by cotter	P = 2 × σc × t × (D_o − d)	

The cotter taper of 1:30 causes the cotter to wedge tight as it is driven in. The taper is not part of the capacity calculation, but it is the locking mechanism and should be explained in the report.

## 4. Procedure

Part A: Drawing study

Identify the rod, socket, gib, and cotter in the drawing.
Record the proportions in terms of D (Section 3), and then calculate the absolute values once D is measured.
Note the locking arrangement: the cotter is tapered at 1:30 and is driven through the slots. The gib sits between the cotter and the socket.

Part B: Analytical design (Python)

Clone the repository and run python gib_cotter.py.
The program computes the six capacities, identifies the governing mode, and calculates the margin of each mode over the design load.
Results are printed to the console and saved to results/gib_cotter_results.csv.

Part C: Physical tensile test (optional, lab)

Measure the rod diameter D with a micrometer at three locations, and record the mean. Use this value in the script (D).
Assemble the joint: insert the rod into the socket, align the slots, place the gib, and drive the cotter through with a soft-faced hammer until it is snug.
Fix the socket end and the rod end in the UTM grips.
Apply the load gradually at a constant rate (about 1 kN/min) and record the load at failure.
Repeat the test three times and record the readings.
Enter the mean failure load in kN in the script (MEASURED_LOAD_KN) and run it to compute the deviation.

Part D: Analysis

Compare the design load with the measured failure load.
Identify which component failed in the test (for example, the rod at the slot or the cotter bearing on the socket) and compare it with the governing mode.
Discuss the reasons for any difference, such as friction at the gib, misalignment of the slots, and the simplified shear area.

## 5. Output
<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/832b292d-71d3-4d33-9d4d-0e34dc60526b" />

## 8. Conclusion

The gib and cotter joint can safely carry an axial load of about 46.6 kN, with D = 40 mm. Tension of the rod at the slot governs the design. The socket, both shear checks, and the crushing checks all have adequate margin.
