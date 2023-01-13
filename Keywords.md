PaSSion needs an input file to start running a simulation. We can specify all sorts of parameters in this input file. 

* ARATIO
   1. Floating point value between 0 and 1 defining the desired acceptance ratio for particle Monte Carlo moves.
   2. (Only when running NPT) Floating point value between 0 and 1 defining the desired acceptance ratio for volume Monte Carlo moves.

* BETA
   1. Floating point value defining inverse reduced temperature.

* TEMP
   1. Floating point value defining reduced temperature.

* BINARY -
  Run a simulation where there is a binary system (in terms of particle interactions)
  1. (optional) Floating point value between 0 and 1 defining the relative number of each species.

* BOP -
  Calculate Steinhardt bond-orientational order parameters for the system during the simulation.
  1. Integer defining the minimum l value.
  2. Integer defining the maximum l value.
  3. Integer defining the step in l value between the minimum and maximum.
  4. Integer taking a value of 1 or 0 (true or false) to calculate q<sub>l</sub>.
  5. Integer taking a value of 1 or 0 (true or false) to calculate q<sub>l</sub>.
  6. Integer taking a value of 1 or 0 (true or false) to calculate Q<sub>l</sub>.
  7. Integer taking a value of 1 or 0 (true or false) to calculate q<sub>l(i)</sub> · q<sub>l(j)</sub>.
  8. Floating point value defining the radial cutoff to be used when identifying nearest neighbours.

* CBOP -
 Same as BOP, must using cluster centres rather than elementary particles

* CELL -
  Use cell-list to identify nearest neighbours.

* CLUSTER -
  Use simple cluster moves
  1. Floating point value between 0 and 1 defining the ratio of cluster moves to single particle moves.
  2. Integer value identifying which rigid-body site to use when building the clusters.
  3. (optional) Floating point value between 0 and 1 defining the ratio of “full” cluster moves to “closed”
  cluster moves (not to be used as standard).

* CONTINUE -
  Continue a simulation from the final configuration of a previous simulation. To work the simulation must
  be run from a subdirectory of the directory where the original simulation was run.

* CUBIC -
  Use a cubic simulation cell

* DNA -
  Run a simulation with particles having specific interactions.

* ORTHO -
  Use an orthorhombic simulation cell

* CUTOFF
  1. Floating point value defining the cutoff of the potential energy function.

* DENSITY
  1. Floating point value defining the density of the system

* PACKING
  1. Floating point value defining the packing fraction of the system

* DIM
  1. Integer defining the dimensionality of the system.

* DIVERGENCE
  1. Integer defining the frequency (in terms of Monte Carlo cycles) with which to check the divergence of the potential energy calculated along the Monte Carlo trajectory as compared to the true potential energy.
  2. Floating point value defining the divergence tolerance.

* ENSEMBLE
  1. Integer taking a value of 1, 2, 3 or 4.
  > (a) 1 - NVT ensemble
  > (b) 2 - NPT ensemble with isotropic scaling
  > (c) 3 - NPT ensemble where each edge can vary independently.
  > (d) 4 - NPz T ensemble (only for interface pinning).

* FL_FE -
  Perform Frenkel Ladd free energy calculation.
  1. Integer value of 1 or 2
  > (a) 1 - Calculate free energy difference between ideal Einstein Crystal and interacting Einstein crystal.
  > (b) 2 - Calculate components of the integral which gives the free energy difference between the interacting Einstein crystal and the interacting crystal.
  2. Floating point value defining the translational spring constant.
  3. Floating point value defining the ratio of the orientational spring constant to that of the translational spring constant.

* LRGSTXCLSTR -
  Calculate the largest crystalline cluster at each dump step using the q<sub>l(i) </sub> · q<sub>l(j) </sub> order parameter. The largest cluster is calculated using the iterative depth-first search algorithm (not the recursive one). Requires BOP keyword as well, with the 7th parameter set to 1.
  1. Integer defining value of l to use.
  2. Floating point value defining the minimum value of q<sub>l(i) </sub> · q<sub>l(j) </sub> for a crystalline bond.
  3. Floating point value defining the maximum value of q<sub>l(i) </sub> · q<sub>l(j) </sub> for a crystalline bond.
  4. Integer defining the minimum number of crystalline bonds a particle needs to be considered crystalline.
  5. Integer defining the maximum number of crystalline bonds a particle needs to be considered crystalline.
  6. (optional) Floating point value defining a second minimum value of q<sub>l(i) </sub> · q<sub>l(j) </sub> for a crystalline bond.
  7. (optional) Floating point value defining a second maximum value of q<sub>l(i) </sub> · q<sub>l(j) </sub> for a crystalline bond.
  8. (optional) Integer defining the minimum number of crystalline bonds, according to the first set of limits, a particle needs to be considered crystalline.
  9. (optional) Integer defining the maximum number of crystalline bonds, according to the first set of limits, a particle needs to be considered crystalline.
  10. (optional) Integer defining the minimum number of crystalline bonds, according to the second set of limits, a particle needs to be considered crystalline.
  11. (optional) Integer defining the maximum number of crystalline bonds, according to the second set of limits, a particle needs to be considered crystalline.

* IPIN -
  Perform an interface pinning calculation to compute ∆<sub>μsolid-liquid.
  1. Floating point value defining the strength of the harmonic field applied to the interface.
  2. Floating point value defining the value at which the order parameter being used is to be pinned at.
  3. Floating point value defining the difference in the order parameters between the solid and liquid phases.

* HALFS -
  Apply harmonic trap to translational and rotational coordinates of particles with negative z-coordinates.
  Used to equilibrate the mixed solid/fluid system before an interface pinning simulation. To be used with the N V T ensemble.
  1. Floating point value defining the strength of the translational harmonic field applied to the particles.
  2. Floating point value defining the strength of the orientational harmonic field applied to the particles.

* LATTICE -
  Start the simulation from an initial crystal structure. Currently there are 10 starting crystal structures.
  1. Integer defining the ID of the crystal structure to start from. The values in the brackets denotes the number of particles in the unit cell. Those with two values have both a cubic and orthorhombic unit cell which can be chosen using the CUBIC or ORTHO keyword, respectively.
  > (a) 1 - cubic close-packed (4/6)
  > (b) 2 - hexagonal close-packed (4)
  > (c) 3 - double hexagonal close-packed (8)
  > (d) 4 - body-centered cubic (2)
  > (e) 5 - simple cubic (1)
  2. Integer defining the number of unit cells in the x-direction.
  3. Integer defining the number of unit cells in the y-direction.
  4. Integer defining the number of unit cells in the z-direction.

* NPART
  1. Number of particles in the simulation cell.

* PRESSURE
  1. Floating point value defining the pressure of the system.

* PRINT
  1. Integer defining the frequency with which to dump energy data.
  2. Integer defining the frequency with which to dump position and orientation data. 


* STEPS
  1. Integer defining the total number of Monte Carlo cycles.
  2. Integer defining the number of equilibration cycles.
  3. Integer defining the size of blocks for block averaging.

* STEPSIZE
  1. Floating point value defining the initial translational step size.
  2. Floating point value defining the initial rotational step size.
n.b. these values will be adjusted during the equilibration stage of the simulation to achieve an acceptance ratio of ~0.3

* STEPVLM
  1. Floating point value defining the initial volume step size.

* VERBOSE -
  Dump XYZ file during the entire simulation.

* SEED
  1. Integer used to seed the psuedo-random number generator.

* HS -
  Simulate hard-sphere system

* GLJ -
  Simulate generalised Lennard-Jones system.
  1. Floating point value defining Lennard-Jones exponent.

* KF -
  Simulate patchy Kern-Frenkel system.
  1. Integer defining the number of patches (2,3 or 4) The following input parameters depends on the number of patches. In general it goes well-depth of patches (excluding A patch), half-width of the patches and range of the interaction.

* PGLJ -
  Simulate patchy generalised Lennard-Jones system.
  1. Floating point value defining Lennard-Jones exponent.
  2. Floating point value defining width of Gaussian applied to the normal GLJ potential.
  3. Integer defining the number of patches (4 or 6)

* CPP -
  Simulate continuous patchy particle system.
  1. Integer defining the number of patches (2, 3 or 4) The following input parameters depends on the number of patches. In general it goes well-depth of patches (excluding A patch), half-width of the patches, range of the interaction minimum (λ), range of the interaction s and the inverse Debeye length κ

* DMBLGLJ -
  Simulate dumbbell particles interacting via a site-site generalised Lennard-Jones potential.
  1. Integer defining the number of sites, can be 2 or 3.
  2. Floating point value defining Lennard-Jones exponent.
  3. Floating point value defining σ<sub>BB.
  4. Floating point value defining ε<sub>BB.
  5. (optional) Floating point value defining σ<sub>CC.
  6. (optional) Floating point value defining ε<sub>CC.


% 2D surface version - %
* 2DSURF - Use an attractive surface on the negative z plane.

This version uses a 3D box with a surface on the negative z plane. The box set-up is the same but when using the LATTICE keyword, only 1 z layer should be used. The first patch defined in using the KF keyword deals with the patch which faces the surface. 


