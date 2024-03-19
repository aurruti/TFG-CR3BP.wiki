This python code base was developed for the final thesis of my bachelor's degree in Aeerospace Engineering; directed by Adrià Rovira (gAGE-UPC) and Ariadna Farrés (NASA - Goddard Center). You can find the full thesis and relevant references in [the publication](http://hdl.handle.net/2117/384831) or by consulting the PDF in the repository. Note that the same information available in this page can be found in Appendix 2 in the publication.

[TFG_Thesis.pdf](https://github.com/aurruti/TFG-CR3BP/files/14654138/TFG_Thesis.pdf)

Do remember to have a look at the README file for terms of usage!

# The Codebase
For the code of this thesis, Python version 3.10.7 has been used, along commonly used libraries to ease coding: NumPy, SciPy, and MatPlotLib. The developed code for this thesis is modular at its core. This is to mean that the code is structured in a way to be reusable for other need, by implementing very broad functions that may be used for a variety of needs. For instance, the mass parameter (μ) is just an input from NASA-JPL that is stored in the GMdata.txt data file, but it could theoretically be changed for any other mass parameter of choice. The Python file that contains the whole set of functions is the conveniently named aux_functions.py file, from where the rest of the code calls the functions needed to obtain the desired results.


On the other hand, data from relevant steps is stored in a folder (called “data”) to avoid repeating computations each time it is needed. This means, however, that all code should be executed in order to generate the data required for every following step (the only standalone file is the general, aux_functions.py functions file that can be repurposed for any other needs).  Thus, the totality of the code should be executed in the following order:

1. lagrange_points.py
2. Computation of periodic orbits
> * LyapunovL1.py
> * LyapunovL2.py
> * PlanarL4.py
> * PlanarL5.py
3. Computation of Transfers
> * TransfersL1.py
> * TransfersL2.py

# Files and Structure

![code_flowchart](https://github.com/aurruti/TFG-CR3BP/assets/110408520/398f95db-c025-40f1-9e54-bf2aa64fc76d)

For convenience, the figure depicts the code structure to obtain the objective, optimized transfer paths from L1 and L2 to L4 and L5. The resulting data from the code’s execution is structured in the following manner:
* GMdata.txt: Includes:
> * G (Universal Gravitational Constant)
> * GMSun (mass parameter of the Sun)
> * GMEarth (mass parameter of the Earth)
> * GMMoon (mass parameter of the Moon)
> All from NASA-JPL.
* LagrangePoints.txt: Includes:
> * xL1 (ˆx coordinate of L1)
> * xL2 (ˆx coordinate of L2)
> * xL4 (ˆx coordinate of L4)
> * xL5 (ˆx coordinate of L5)
*  L1 LyapunovOrbits.py: Includes:
> * x01 y01  ̇x01  ̇y01 Torbit1 (Initial state vector of the First Lyapunov orbit around L1, plus its orbital period)
> * x02 y02  ̇x02  ̇y02 Torbit2 (Initial state vector of the Second Lyapunov orbit around L1, plus its orbital period)
> . . .
> * x0n y0n  ̇x0n  ̇y0n Torbitn (Initial state vector of the nth Lyapunov orbit around L1, plus its orbital period)
* L2 LyapunovOrbits.py: _Same as L1 LyapunovOrbits.txt_
* L4 PlanarOrbits.py: _Same as L1 LyapunovOrbits.txt_
* L5 PlanarOrbits.py: _Same as L1 LyapunovOrbits.txt_


