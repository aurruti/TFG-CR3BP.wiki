# L1\_Transfers.py

To find the desired transfers, first the STM/Monodromy matrix of a departure orbit around L1 is computed by propagating the necessary equations. From there, the relevant unstable direction is calculated to optimize the initial needed perturbation to get the closest approach to L4. That is saved to then optimize for the point in the trajectory where doing a mid-course change of velocity minimizes the total ∆V budget including the later needed orbital insertion into a periodic orbit around L4.

# L2\_Transfers.py

In the same way of the transfers from L1 to L4, the closest approach to L5 is optimized for from the unstable direction departing from a Lyapunov orbit around L2. Then, the required ∆V budget is also minimized regarding the position of the mid-course change of speed, accounting for the two changes of velocity needed (mid-course and orbital insertion).