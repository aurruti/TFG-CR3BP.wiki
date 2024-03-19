# aux_functions.py
aux_functions.py is the backbone of all the developed code. A description of the inputs, outputs, needs, and other relevant information regarding every developed function is included here for easier understanding of the code.

* load\_basic\_data (computes the mass parameter μ)
> – Inputs: None

> – Outputs: mu earthsun (float)

> – Requires: .txt file at “data/GMdata.txt”

* import\_LP (imports locations of the Lagrange Points)
> – Inputs: None

> – Outputs: L1 (float), L2 (float), L4 (float), L5 (float)

> – Requires: .txt file at “data/LagrangePoints.txt”

* system\_plot (plots the basic CR3BP space with Sun, Earth, and the Key Lagrange Points)
> – Inputs: mu earthsun (float), L1 (float), L2 (float), L4 (float), L5 (float), xlim (2x1 array-like), ylim (2x1 array-like), zoom (int), showSun (bool), showEarth (bool), showL1 (bool), showL2 (bool), showL4 (bool), showL5 (bool)

> – Outputs: ax (axis object)

* Jacobi\_c (computes the Jc of a given state vector)
> – Inputs: s (4x1 array-like), mu (float)

> – Outputs: Jc (float)

* CR3BP\_ds (returns the first temporal derivatives of a given state vector)
> – Inputs: s (4x1 array-like), mu (float)

> – Outputs: ds (4x1 array-like)

* shoot (propagates a state vector a given amount of time, and optionally outputs it as a figure)
> – Inputs: mu (float), s (4x1 array-like), tspan (float), style (string), t0 (float), res (float)

> – Outputs: sol (solution-type object)

* shoot\_to\_poincare\_x (propagates a given state vector until it crosses a Poincar ́e section defined at a constant ˆx coordinate a desired number of times)
> – Inputs: mu (float), s ini (4x1 array-like), bstep (float), style (string), crossings (float), x obj (float)

> – Outputs: s end (4x1 array-like), t poincare (float)

* shoot\_to\_poincare\_y (propagates a given state vector until it crosses a Poincar ́e section defined at a constant ˆy coordinate a desired number of times)
> – Inputs: mu (float), s ini (4x1 array-like), bstep (float), style (string), crossings (float), y obj (float)

> – Outputs: s end (4x1 array-like), t poincare (float)

* CR3BP\_A (returns the corresponding Jacobian of the equations of motion A for a given point)
> – Inputs: x (float), y (float), mu (float)
> – Outputs: A (4x4 array-like)
* clear\_small (removes very small numbers that result from numerical processes and that should be considered zero)
> – Inputs: matrix (array-like), tol (float)

> – Outputs: matrix (array-like)

* remove\_i (removes imaginary parts form a given set of eigenvectors)
> – Inputs: veps (array-like)

> – Outputs: C (array-like)

* lin\_eq\_c1 (returns the linear approximation of the equations of motion around the collinear points, assuming A3 = A4 = 0)
> – Inputs: vaps (float), A1 (float), A2 (float), y0 (float)

> – Outputs: t0 (float), x (float), dx (float), dy (float)

* lin\_eq\_c2 (returns the linear approximation of the equations of motion around the collinear points, assuming A1 = A2 = 0)
> – Inputs: vaps (float), A3 (float), A4 (float), y0 (float)

> – Outputs: t0 (float), x (float), dx (float), dy (float)
* lin\_eq\_1 (returns the linear approximation of the equations of motion around the equilateral points, assuming A3 = A4 = 0)

> – Inputs: C, mvaps (float), A1 (float), A2 (float), y0 (float)

> – Outputs: t0 (float), x (float), dx (float), dy (float)

* lin\_eq\_2 (returns the linear approximation of the equations of motion around the equilateral points, assuming A1 = A2 = 0)
> - Inputs: C, mvaps (float), A3 (float), A4 (float), y0 (float)

> – Outputs: t0 (float), x (float), dx (float), dy (float)

* variationals (returns the first derivative of an STM for a given state-vector)
> – Inputs: x (4x1 array-like), mu (float)

> – Outputs: var (4x4 array-like)

* variationals\_prop (returns the STM of a given trajectory after propagating them a given timespan)
> – Inputs: mu (float), s0 (4x1 array-like), tspan (float), t0 (float)

> – Outputs: phi (4x4 array-like)