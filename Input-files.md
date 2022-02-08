PaSSion needs an input file to start running a simulation. We can specify all sorts of parameters in this input file. 

* NPART - the number of particles in the simulation.
* MC - this is a Monte Carlo simulation.
* ARATIO - the acceptance ratio for trial moves in the simulation, this should typically stay around 0.3.
* LATTICE - the lattice type to start from (1 = FCC, 4 = BCC, 5 = SC).
* ENSEMBLE - 1 = NVT, 2 = NPT.
* CUBIC - use a cubic unit cell.
* STEPS - 
* DIM - the dimensionality of the system.
* STEPSIZE - how big of a change we make to coordinates in trial moves.
* PRINT - How frequently the output is printed.
* CUTOFF - 
* CELL - use a cell list for efficiency. 
* TEMP - set a unitless temperature for the simulation.
* ETP - in order: number of patch sites, the exponent of the Lennard-Jones potential, aspect ratio of the particles, position of the minimum in the potential, inverse patch-patch interaction range, patch A half angle, patch B half-angle, strength of the B-B interaction.
* DIVERGENCE - to do with the error in calculations.
* DENSITY - density of the system.
* VERBOSE - optional - prints output to the terminal, handy for debugging etc. 