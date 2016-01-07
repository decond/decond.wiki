In this tutorial, 1 _m_ NaCl aqueous solution (18 NaCl and 1000 water molecules) simulated with GROMACS 5.1.x in double precision will be used for demonstration to show how the spatial decomposition is done through Decond step by step.

The tutorial is divided to two parts:  

Part 1
------
* [0. Preparing the system](#0-preparing-the-system)

* [1. Energy minimization](#1-energy-minimization)

* [2. Equilibration - _NVT_](#2-equilibration---nvt)

* [3. Equilibration - _NPT_](#3-equilibration---npt)

  - [3-1. Berendsen barostat](#3-1-berendsen-barostat)

  - [3-2. Parrinello-Rahman barostat](#3-2-parrinello-rahman-barostat)

* [4. Production - _NPT_](#4-production---npt)

* [5. Production - _NVE_](#5-production---nve)

Part 2
-------
