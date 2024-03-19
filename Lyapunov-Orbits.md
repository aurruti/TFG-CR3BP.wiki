# Lyapunov\_L1.py

Using the Identification-Correction-Continuation method detailed in Part 2 of the thesis, a set of periodic orbits around L1 have been mapped. Here, it is interesting to note that the steps taken when the continuation is made to the next orbit need to be very small to ensure convergence due to the saddle-point stability of L1. Thus, only one every a hundred orbits calculated is actually stored and displayed on screen.

# Lyapunov\_L2.py

In the same way of L1, an Identification-Correction-Continuation scheme has been applied only saving a small fraction of the orbits generated (this time, one every two hundred).

# Lyapunov\_L4.py
In the same way of the collinear points, an Identification-Correction-Continuation scheme has been applied. Note, however, the equations of motion need to be linearized to obtain the starting orbit, so the first line vary slightly when compared to the previous ones. This time, larger steps when the continuation is made to the next orbit are possible, and thus every orbit is saved and displayed.

# Lyapunov\_L5.py
In the same way of L4, an Identification-Correction-Continuation scheme has been applied once the linearized equations of motion have resulted in a periodic orbit around L5.