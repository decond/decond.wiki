Part 1. Sampling
================
The goal of part 1 is to obtain the [`corr.c5`](https://github.com/decond/decond/wiki/Correlation-data-file-(corr.c5)) files, which will be further analyzed by [`dec`](https://github.com/decond/decond/wiki/Using-dec) in [[part 2|NaCl-aqueous-solution:-Part-2.-Analyzing]]. Part 1 is divided into the following stages:  

* [0. Preparing the system](#0-preparing-the-system)

* [1. Energy minimization](#1-energy-minimization)

* [2. Equilibration - _NVT_](#2-equilibration---nvt)

* [3. Equilibration - _NPT_](#3-equilibration---npt)

  - [3-1. Berendsen barostat](#3-1-berendsen-barostat)

  - [3-2. Parrinello-Rahman barostat](#3-2-parrinello-rahman-barostat)

* [4. Production - _NPT_](#4-production---npt)

* [5. Production - _NVE_](#5-production---nve)


0. Preparing the system
-----------------------
In this preparation stage, the goal is to obtain the `.gro` (initial configuration) and `.top` (forcefield) files for the system. If these files are already available to you, you can skip to the [next stage](#1-energy-minimization).

1. Create a working directory

   ```shell
   mkdir ~/nacl-tutorial
   ```

2. Create a sub-directory for system preparation

   ```shell
   mkdir ~/nacl-tutorial/0-prep
   cd ~/nacl-tutorial/0-prep
   ```

3. Get `water.gro`  
   Create a box of water solvent with 1036 water molecules (36 of them will be replaced with Na and Cl ions later) by the [`gmx-solvate`](http://manual.gromacs.org/programs/gmx-solvate.html) command

   ```
   gmx_d solvate -box 3.2 3.2 3.2 -o water.gro -maxsol 1036
   ```

   > The box size `3.2` is determined by trial and error so that the box can contain more than 1036 water molecules; the maximum water number is limited by the `-maxsol` option.


4. Get `water.top`  
   Using `gmx-pdb2gmx` to generate the forcefield topology for water
   ```
   gmx_d pdb2gmx -f water.gro -p water.top
   ```
   When prompted, choose `AMBER99` and then `TIP3P`.

4. Make `water.mdp`  
   Create a file `water.mdp` containing only the following line
   ```
   integrator = steep
   ```
   > This can be done through a one-line script `echo "integrator = steep" > water.mdp`

5. Get `water.tpr`  
   Run `gmx-grompp` to obtain the `tpr` file
   ```
   gmx_d grompp -f water.mdp -c water.gro -p water.top -o water.tpr
   ```

6. Get `solution.gro`
   ```
   gmx_d genion -s water.tpr -np 18 -pname NA -nn 18 -nname CL -o solution.gro -p water.top
   ```
   When prompted, select the `SOL` group.

7. Rename `water.top` to `solution.top`  
   In the previous step, `gmx-genion` has modified `water.top` for us to include the ions. We can simply rename the water topology and use it for the solution system.

   ```
   mv water.top solution.top
   ```

8. Enlarge cell box to avoid atom collision  
   If we use `vmd` and then type `pbc box` to look at the simulation box, we may find that some water molecules are out of box, which may cause problems later. The simplest solution is to enlarge the box by modifying the last line of `solution.gro` from
   ```
      3.20000   3.20000   3.20000
   ```
   to, say,
   ```
      3.80000   3.80000   3.80000
   ```

   > How much to enlarge is quite arbitrary. Trial and error is our faithful friend. Just remember the goal here is to avoid the system [blowing up](http://www.gromacs.org/Documentation/Terminology/Blowing_Up). If something goes wrong later when doing energy minimization or equilibration, try to come back here and enlarge the system more.

Now, we have finished preparing the system and obtained the `solution.gro` and `solution.top`.


1. Energy minimization
-----------------------
1. Create a sub-directory for energy minimization

   ```shell
   mkdir ~/nacl-tutorial/1-em
   cd ~/nacl-tutorial/1-em
   ```

2. Create `em.mdp`

   ```
   integrator = steep
   nsteps     = 10000

   cutoff-scheme = Verlet
   ns_type       = grid
   pbc           = xyz

   coulombtype      = PME
   coulomb-modifier = Potential-shift-Verlet
   rcoulomb         = 1.2

   vdwtype      = Cut-off
   vdw-modifier = Potential-shift-Verlet
   rvdw         = 1.2
   DispCorr     = no

   constraints = hbonds
   ```
   > Read the [manual](http://manual.gromacs.org/documentation/5.1.1/user-guide/mdp-options.html) for details about all the options in `mdp` file

3. Get `em.tpr`
   ```
   gmx_d grompp -f em.mdp -c ../0-prep/solution.gro -p ../0-prep/solution.top -o em.tpr
   ```
   Read the output of `grompp` carefully. See if there is any Warning or Note that needs to be taken care of.


4. Create `run_em.sh`

   ```shell
   #PBS -l nodes=1:ppn=12
   #PBS -N em

   cd $PBS_O_WORKDIR
   NPROCS=`wc -l <$PBS_NODEFILE`

   GMDIR=$HOME/local/gromacs-5.1.1/bin
   MDRUN=$GMDIR/mdrun_mpi_d

   STAGE=em

   mpirun -machinefile $PBS_NODEFILE -n $NPROCS $MDRUN -deffnm $STAGE
   ```
   > You may have to modify the job script to suit your machine

5. Submit `run_em.sh`
   ```
   qsub run_em.sh
   ```

6. Read the log file `em.log` to see if the job finished correctly. You should see something like this:
   ```
   $ tail em.log
    PME 3D-FFT            12    1       9794       0.115          9.143   0.6
    PME 3D-FFT Comm.      12    1      19588       0.124          9.935   0.7
    PME solve Elec        12    1       4897       0.115          9.151   0.6
   -----------------------------------------------------------------------------

                  Core t (s)   Wall t (s)        (%)
          Time:      227.661       19.046     1195.3
                  (steps/hour)
   Performance:       925600.4
   Finished mdrun on rank 0 Mon Jan  4 20:32:37 2016
   ```

You should now have obtained the trajectory file `em.trr`, which will be used as the initial configuration for the next stage.


2. Equilibration - _NVT_
-----------------------
Run _NVT_ simulation to roughly mix the solute and solvent and make the atoms fill the space more evenly.

1. Create a sub-directory for _NVT_ equilibration

   ```shell
   mkdir ~/nacl-tutorial/2-eq-nvt
   cd ~/nacl-tutorial/2-eq-nvt
   ```

2. Create `eq-nvt.mdp`

   ```
   integrator = md
   dt         = 0.001  ;1 fs
   nsteps     = 100000  ;100 ps
   
   cutoff-scheme = Verlet
   ns_type       = grid
   pbc           = xyz
   
   coulombtype      = PME
   coulomb-modifier = Potential-shift-Verlet
   rcoulomb         = 1.2
   
   vdwtype      = Cut-off
   vdw-modifier = Potential-shift-Verlet
   rvdw         = 1.2
   DispCorr     = no
   
   constraints = hbonds
   
   tcoupl  = v-rescale
   tau-t   = 1.0
   ref-t   = 298
   tc-grps = System
   
   gen_vel  = yes
   gen_temp = 298
   ```
   > `integrator` is changed to `md`; add timestep `dt`; set `nsteps` to 100 ps; add temperature coupling `tcoupl` and related parameters; add generation of velocities `gen_vel`.

   > Small timestep (1 fs) is used for the initial run of the un-equilibrated system.

   
3. Get `eq-nvt.tpr`

   ```
   gmx_d grompp -f eq-nvt.mdp -c ../1-em/em.tpr -t ../1-em/em.trr -p ../0-prep/solution.top -o eq-nvt.tpr
   ```

4. Create `run_eq-nvt.sh`

   ```shell
   #PBS -l nodes=1:ppn=12
   #PBS -N eq-nvt

   cd $PBS_O_WORKDIR
   NPROCS=`wc -l <$PBS_NODEFILE`

   GMDIR=$HOME/local/gromacs-5.1.1/bin
   MDRUN=$GMDIR/mdrun_mpi_d

   STAGE=eq-nvt

   mpirun -machinefile $PBS_NODEFILE -n $NPROCS $MDRUN -deffnm $STAGE
   ```

5. Submit `run_eq-nvt.sh`  
   ```
   qsub run_eq-nvt.sh
   ```

6. Check `eq-nvt.log`
   See if the job finished successfully.

You should now have the [checkpoint file](http://manual.gromacs.org/documentation/5.1.1/user-guide/file-formats.html?highlight=cpt%20file#cpt) `eq-nvt.cpt`, which will be used as the initial configuration in the next stage.


3. Equilibration - _NPT_
-----------------------
Two phases are needed for this stage, each with different methods of pressure coupling.

### 3-1. Berendsen barostat
Use the [Berendsen barostat](http://manual.gromacs.org/documentation/5.1.1/user-guide/mdp-options.html#mdp-value-pcoupl=Berendsen) first since the system pressure is still far from equilibrium.

1. Create a sub-directory for _NPT_ equilibration

   ```shell
   mkdir ~/nacl-tutorial/3-eq-npt
   cd ~/nacl-tutorial/3-eq-npt
   ```

2. Create `eq-npt-ber.mdp`  

   ```
   integrator = md
   dt         = 0.002  ;2 fs
   nsteps     = 500000  ;1 ns
   
   cutoff-scheme = Verlet
   ns_type    = grid
   pbc        = xyz
   
   coulombtype      = PME
   coulomb-modifier = Potential-shift-Verlet
   rcoulomb         = 1.2
   
   vdwtype      = Cut-off
   vdw-modifier = Potential-shift-Verlet
   rvdw         = 1.2
   DispCorr     = no
   
   constraints = hbonds
   
   tcoupl  = v-rescale
   tau-t   = 1.0
   ref-t   = 298
   tc-grps = System
   
   pcoupl          = Berendsen
   tau-p           = 1.0
   ref-p           = 1.0
   compressibility = 4.5e-5
   
   gen-vel = no
   ```
   > `dt` is changed to 2 fs; `nsteps` set to 1 ns; add pressure coupling `pcoupl` and related parameters; turn off velocity generation

3. Get `eq-npt-ber-0.tpr`

   ```
   gmx_d grompp -f eq-npt-ber.mdp -c ../2-eq-nvt/eq-nvt.tpr -t ../2-eq-nvt/eq-nvt.cpt -p ../0-prep/solution.top -o eq-npt-ber-0.tpr
   ```

   > The reason that there is `-0` appended in the `tpr` filename is that, there may need several runs before the system reaches a desired state, so the appended index gives us the flexibility in the naming for future runs.

4. Create `run_eq-npt-ber.sh`

   ```shell
   #PBS -l nodes=1:ppn=12
   #PBS -N eq-npt-ber
   
   cd $PBS_O_WORKDIR
   NPROCS=`wc -l <$PBS_NODEFILE`
   
   GMDIR=$HOME/local/gromacs-5.1.1/bin
   MDRUN=$GMDIR/mdrun_mpi_d
   
   STAGE=eq-npt-ber-0
   
   mpirun -machinefile $PBS_NODEFILE -n $NPROCS $MDRUN -deffnm $STAGE   
   ```

5. Submit `run_eq-npt-ber-0.sh`  
   ```
   qsub run_eq-npt-ber-0.sh
   ```

6. Check `eq-npt-ber-0.log`  
   See if the job finished successfully.

7. Check if the volume has reached a stable state  
   Use `gmx-energy` to extract the volume data  
   ```
   gmx_d energy -f eq-npt-ber-0.edr
   ```
   Select `Volume` when prompted and press `Enter` two times. A file called `energy.xvg` will appear. Examine the `energy.xvg` by a text editor or even better by [`xmgrace`](http://plasma-gate.weizmann.ac.il/Grace/) which plots the data visually
   ```
   xmgrace energy.xvg
   ```
   and you may see something like this  
   ![nacl-eq-npt-ber-pressure](./assets/nacl-eq-npt-ber-volume.png)

   This picture shows that the volume has become stable. There is no ascending nor descending trend. So we can skip the next step and proceed to the next phase 3-2. It also shows that we actually only need to run `eq-npt-ber` for about 100 ps to reach the stable volume.

   > X-window is needed when using `xmgrace`

8. If the volume exhibits a trend that is either increasing or decreasing, you may need to run one or more `eq-npt-ber` runs by repeating the steps below:

   1. You may choose to use the same `eq-npt-ber.mdp` or modify its `nsteps` to run longer or shorter.

   2. Get `eq-npt-ber-1.tpr` (or `eq-npt-ber-<i>.tpr`) by reading the previous `eq-npt-ber-0.cpt` (or `eq-npt-ber-<i-1>.cpt`) and `eq-npt-ber-0.tpr` (or `eq-npt-ber-<i-1>.tpr`)

      ```
      gmx_d grompp -f eq-npt-ber.mdp -c ../3-eq-npt/eq-npt-ber-0.tpr -t ../3-eq-npt/eq-npt-ber-0.cpt -p ../0-prep/solution.top -o eq-npt-ber-1.tpr
      ```

   3. Modify the `STAGE` variable in `run_eq-npt-ber.sh` and submit the job script.

   4. Repeat step 6. and 7. to see if more `eq-npt-ber` runs are needed.


### 3-2. Parrinello-Rahman barostat
In this phase, we work under the same directory as in phase 3-1.

1. Create `eq-npt-par.mdp`
   ```
   integrator = md
   dt         = 0.002  ;2 fs
   nsteps     = 5000000  ;10 ns

   cutoff-scheme = Verlet
   ns_type       = grid
   pbc           = xyz

   coulombtype      = PME
   coulomb-modifier = Potential-shift-Verlet
   rcoulomb         = 1.2

   vdwtype      = Cut-off
   vdw-modifier = Potential-shift-Verlet
   rvdw         = 1.2
   DispCorr     = no

   constraints = hbonds

   tcoupl  = nose-hoover
   tau-t   = 1.0
   ref-t   = 298
   tc-grps = System

   pcoupl          = Parrinello-Rahman
   tau-p           = 1.0
   ref-p           = 1.0
   compressibility = 4.5e-5

   gen-vel      = no
   continuation = yes
   ```

   > `nsteps` is extended to 10 ns; `tcoupl` set to `nose-hoover`; `pcoupl` set to `Parrinello-Rahman`; add `continuation = yes`.

   > Here the 10 ns is quite arbitrary. You can either choose a long time and run once or a short time but run multiple times. In any case, you have to examine various statistical variables such as volume and energy to see if the system has reached an equilibrium state.


2. Get `eq-npt-par-0.tpr`

   ```
   gmx_d grompp -f eq-npt-par.mdp -c eq-npt-ber-0.tpr -t eq-npt-ber-0.cpt -p ../0-prep/solution.top -o eq-npt-par-0.tpr
   ```
   > Note that the `tpr` and `cpt` files used in `-c` and `-t` options, respectively, should be the last ones from the `eq-npt-ber` runs if you have multiple `eq-npt-ber-*.cpt/tpr` files.


3. Create `run_eq-npt-par.sh`

   ```shell
   #PBS -l nodes=1:ppn=12
   #PBS -N eq-npt-par
   
   cd $PBS_O_WORKDIR
   NPROCS=`wc -l <$PBS_NODEFILE`
   
   GMDIR=$HOME/local/gromacs-5.1.1/bin
   MDRUN=$GMDIR/mdrun_mpi_d
   
   STAGE=eq-npt-par-0
   
   mpirun -machinefile $PBS_NODEFILE -n $NPROCS $MDRUN -deffnm $STAGE
   ```

4. Submit `run_eq-npt-par.sh`
   ```
   qsub run_eq-npt-par.sh
   ```

5. When job is finished, check `eq-npt-par-0.log` to see if everything is fine

6. Check the total energy, see if it is stable

   ```
   gmx_d energy -f eq-npt-par-0.edr
   ```
   When prompted, select `Total-Energy`. Examine the output `energy.xvg` as before. You may see something like this:  
   ![nacl-eq-npt-par-energy](./assets/nacl-eq-npt-par-energy.png)

   If the total energy is stable, you can skip the next step and enter the next stage.

7. If the total energy is increasing or decreasing, you may have to run one or more `eq-npt-par` runs. Similar to step 3-1-8, the procedures are:

   1. You may choose to use the same `eq-npt-par.mdp` or modify its `nsteps` to run longer or shorter.

   2. Get `eq-npt-par-1.tpr` (or `eq-npt-par-<i>.tpr`) by reading the previous `eq-npt-par-0.cpt` (or `eq-npt-par-<i-1>.cpt`) and `eq-npt-par-0.tpr` (or `eq-npt-par-<i-1>.tpr`)

      ```
      gmx_d grompp -f eq-npt-par.mdp -c ../3-eq-npt/eq-npt-par-0.tpr -t ../3-eq-npt/eq-npt-par-0.cpt -p ../0-prep/solution.top -o eq-npt-par-1.tpr
      ```

   3. Modify the `STAGE` variable in `run_eq-npt-par.sh` and submit the job script.

   4. Repeat step 6. and 7. to see if more `eq-npt-par` runs are needed.


4. Production - _NPT_
-----------------------

1. Create a sub-directory for production _NPT_

   ```shell
   mkdir ~/nacl-tutorial/4-md-npt
   cd ~/nacl-tutorial/4-md-npt
   ```

2. Create `md-npt.mdp`

   ```
   integrator = md
   dt         = 0.002  ;2 fs
   nsteps     = 500000  ;1 ns

   cutoff-scheme = Verlet
   ns_type       = grid
   pbc           = xyz

   coulombtype      = PME
   coulomb-modifier = Potential-shift-Verlet
   rcoulomb         = 1.2

   vdwtype      = Cut-off
   vdw-modifier = Potential-shift-Verlet
   rvdw         = 1.2
   DispCorr     = no

   constraints = hbonds

   tcoupl  = nose-hoover
   tau-t   = 1.0
   ref-t   = 298
   tc-grps = System

   pcoupl          = Parrinello-Rahman
   tau-p           = 1.0
   ref-p           = 1.0
   compressibility = 4.5e-5

   gen-vel      = no
   continuation = yes
   ```
   > Th content is basically the same as `eq-npt-par.mdp`. Simply change `nsteps` to 1 ns

2. Create `run_md-npt.sh`  
   The `gmx-grompp` command is included in the job script so that we do not have to manually run `grompp` many times.

   ```shell
   #PBS -l nodes=1:ppn=12
   #PBS -N md-npt

   cd $PBS_O_WORKDIR
   NPROCS=`wc -l <$PBS_NODEFILE`
   MPI_COMMAND="mpirun -machinefile $PBS_NODEFILE -n $NPROCS"

   GMDIR=$HOME/local/gromacs-5.1.1/bin
   MDRUN=$GMDIR/mdrun_mpi_d
   GMX=$GMDIR/gmx_d
   GROMPP="$GMX grompp"

   SYSTEM=../0-prep/solution
   START=../3-eq-npt/eq-npt-par-0
   STAGE=md-npt

   set -e

   for i in {0..9}  # change the simulation start and end here
   do
     if [ $i == 0 ]; then
       ln -s $START.cpt ${STAGE}-$i.cpt
       ln -s $START.tpr ${STAGE}-$i.tpr
     else
       $GROMPP -f $STAGE.mdp -c ${STAGE}-$((i-1)).tpr -p $SYSTEM.top \
         -o ${STAGE}-$i.tpr -t ${STAGE}-$((i-1)).cpt
       $MPI_COMMAND $MDRUN -deffnm ${STAGE}-$i
     fi
   done
   ```
   Notice the for-loop line `for i in {0..9}`. The numbers in the braces means the start and end of the simulations. In the script above, it means to run 10 loops from 0th ns to 9th ns. Each loop generates a `md-run-<i>.cpt` file, which will be used as the initial configuration for each _NVE_ run in the next stage.

   Usually we do not want to submit a job that takes too long, such as an 100-ns job. So this job script is designed so that we can run, say, 10 ns at a time. For the first job, we use
   ```
   for i in {0..9}
   ```
   and for the 2nd job, we change the loop numbers to
   ```
   for i in {10..19}
   ```
   Similarly, for the 3rd job it becomes
   ```
   for i in {20..29}
   ```

   > The [`set -e`](http://stackoverflow.com/questions/821396/aborting-a-shell-script-if-any-command-returns-a-non-zero-value) in the script makes the job terminated whenever a command in the script goes wrong.

3. Submit `run_md-npt.sh`
   ```
   qsub run_md-npt.sh
   ```

5. When the job is finished, check all the `md-npt-*.log` files to see if they finished successfully
   ```
   tail -n 1 md-npt-*.log
   ```
   You should see something like this:
   ```
$ tail -n 1 md-npt-*.log
==> md-npt-1.log <==
Finished mdrun on rank 0 Wed Jan  6 20:04:12 2016

==> md-npt-2.log <==
Finished mdrun on rank 0 Wed Jan  6 20:18:27 2016

==> md-npt-3.log <==
Finished mdrun on rank 0 Wed Jan  6 20:32:44 2016

==> md-npt-4.log <==
Finished mdrun on rank 0 Wed Jan  6 20:46:59 2016

==> md-npt-5.log <==
Finished mdrun on rank 0 Wed Jan  6 21:01:16 2016

==> md-npt-6.log <==
Finished mdrun on rank 0 Wed Jan  6 21:15:32 2016

==> md-npt-7.log <==
Finished mdrun on rank 0 Wed Jan  6 21:29:48 2016

==> md-npt-8.log <==
Finished mdrun on rank 0 Wed Jan  6 21:44:06 2016

==> md-npt-9.log <==
Finished mdrun on rank 0 Wed Jan  6 21:58:21 2016
   ```


If you follow the above steps, you should now have 10 pairs of `md-npt-*.cpt` and `md-npt-*.tpr` files. You can choose to
- do more `md-npt` runs (by modifying the for-loop numbers in `run_md-npt.sh`),
- enter the next stage to run _NVE_ jobs, or
- run both `md-npt` and _NVE_ jobs simultaneously.

It simply depends on your computing resources.


5. Production - _NVE_
-----------------------
There are many ways to design the workflow for running multiple _NVE_ simulations. Here shows only one example. Once you understand the concept, please feel free to modify the workflow to suit your own needs.

1. Create a sub-directory for production _NVE_

   ```shell
   mkdir ~/nacl-tutorial/5-md-nve
   cd ~/nacl-tutorial/5-md-nve
   ```

2. Create `md-nve.mdp`
   ```
   integrator = md
   dt         = 0.002  ;2 fs
   nsteps     = 500000  ;1 ns
   nstxout    = 5
   nstvout    = 5

   cutoff-scheme = Verlet
   ns_type       = grid
   pbc           = xyz

   coulombtype      = PME
   coulomb-modifier = Potential-shift-Verlet
   rcoulomb         = 1.2

   vdwtype      = Cut-off
   vdw-modifier = Potential-shift-Verlet
   rvdw         = 1.2
   DispCorr     = no

   constraints = hbonds

   tcoupl  = nose-hoover
   tau-t   = 1.0
   ref-t   = 298
   tc-grps = System

   pcoupl          = Parrinello-Rahman
   tau-p           = 1.0
   ref-p           = 1.0
   compressibility = 4.5e-5

   gen-vel      = no
   continuation = yes

   nstcomm = 1
   nstcalcenergy = 1
   lincs-iter = 2             ; increase to 2 for NVE
   verlet-buffer-tolerance =  ; to be set later, refer to the NOTE message from grompp
   ```
   > Add `nstxout` and `nstvout`, their values depend on the system; add `nstcomm` and `nstcalcenergy`, set both to 1 so that the motion of center of mass is removed every step; set [`lincs-iter`](http://manual.gromacs.org/documentation/5.1.1/user-guide/mdp-options.html#mdp-lincs-iter) to 2 for energy conservation in _NVE_ simulations

   The value of `verlet-buffer-tolerance` should be set according to the NOTE message of grompp. First run
   ```
   gmx_d grompp -f md-nve.mdp -c ../4-md-npt/md-npt-0.tpr -p ../0-prep/solution.top -o md-nve-test.tpr -t ../4-md-npt/md-npt-0.cpt
   ```
   You should see some NOTE messages, find this one
   ```
   NOTE 2 [file md-nve.mdp]:
     You are using a Verlet buffer tolerance of 0.005 kJ/mol/ps for an NVE
     simulation of length 1000 ps, which can give a final drift of 99%. For
     conserving energy to 1% when using constraints, you might need to set
     verlet-buffer-tolerance to 5.1e-05.
   ```
   Note that the value in the end `5.1e-05` is the number we want. Fill that value to `verlet-buffer-tolerance` in `md-nve.mdp`.

3. Create `md-template` directory that contains all the needed jobs scripts
   ```shell
   mkdir ~/nacl-tutorial/5-md-nve/md-template
   cd ~/nacl-tutorial/5-md-nve/md-template
   ```
   
   In this tutorial we create two job scripts here, one for producing the _NVE_ trajectory, the other for running decond with spatial decomposition
   1. `run_md-nve.sh`
      ```shell
      #PBS -l nodes=1:ppn=12
      #PBS -N md-nve

      cd $PBS_O_WORKDIR
      NPROCS=`wc -l <$PBS_NODEFILE`
      MPI_COMMAND="mpirun -machinefile $PBS_NODEFILE -n $NPROCS"

      GMDIR=$HOME/local/gromacs-5.1.1/bin
      MDRUN=$GMDIR/mdrun_mpi_d
      GMX=$GMDIR/gmx_d
      GROMPP="$GMX grompp"

      SYSTEM=../../0-prep/solution
      PREV=md-npt
      STAGE=md-nve

      $GROMPP -f ../$STAGE.mdp -c $PREV.tpr -p $SYSTEM.top -o ${STAGE}.tpr -t $PREV.cpt
      $MPI_COMMAND $MDRUN -deffnm $STAGE
      ```

   2. `run_decond.sh`
      ```shell
      #PBS -l nodes=1:ppn=12
      #PBS -N decond

      cd $PBS_O_WORKDIR
      NPROCS=`wc -l <$PBS_NODEFILE`
      MPI_COMMAND="mpirun -machinefile $PBS_NODEFILE -n $NPROCS"

      decond=$HOME/local/decond/bin/decond

      trrfile=md-nve.trr
      topfile=../../0-prep/solution.cpp.top
      logfile=md-nve.log

      numframe=100001
      maxlag=10000

      $MPI_COMMAND $decond -ec0 $trrfile $topfile NA 3001 CL 3019 -T $logfile -n $numframe -l $maxlag -sd
      ```

4. Go back to the parent directory `5-md-nve`
   ```
   cd ~/nacl-tutorial/5-md-nve
   ``` 

5. Create `make-nve.sh`
   ```shell
   #!/bin/bash
   set -e

   if [[ ! "$#" == 1 ]]; then
     echo "Usage: $0 <index of md>"
     exit 1;
   fi

   idx=$1
   sdir=../../4-md-npt
   tdir=md$idx

   if [[ -d "md$idx" ]]; then
     echo "md$idx already exists!"
     exit 1;
   fi

   mkdir $tdir

   ln -s $sdir/md-npt-${idx}.cpt $tdir/md-npt.cpt
   ln -s $sdir/md-npt-${idx}.tpr $tdir/md-npt.tpr

   cp -r md-template/* $tdir/
   ```

6. Make `make-nve.sh` an executable
   ```shell
   chmod +x make-nve.sh
   ```
   
7. Run `./make-nve.sh` for each index that has corresponding `md-npt-<i>.tpr` and `md-npt-<i>.cpt` in `~/nacl-tutorial/4-md-npt`.
   ```
   ./make-nve.sh 0
   ./make-nve.sh 1
   ./make-nve.sh 2
   ...
   ...
   ./make-nve.sh 9
   ```
   The corresponding directory `md<i>` will then be created.

   > - Note that `md-npt-0.tpr` and `md-npt-0.cpt` should already be available without running any `md-npt` simulation, since they are simply symbolic links to the last `eq-npt-par-<i>` files.
   >
   > - Other than running through all the indexes one by one, you can make use of the for-loop of shell script
   >   ```
   >   for i in {0..9}; do ./make-nve.sh $i; done
   >   ```

8. Submit `run_md-nve.sh` in each directory `md<i>`

   _e.g._ To submit the job for `md0`
   ```
   cd md0
   qsub run_md-nve.sh
   cd ..
   ```

9. When jobs are finished, check `md-nve.log` file in each `md<i>` to see if the job runs successfully. You should also obtain `md-nve.trr` in each finished `md<i>`.

10. Generate `solution.cpp.top` before running `decond`  
   `decond` needs a self-contained topology file, so `solution.top` needs to be preprocessed first. This step only needs to be done once.
   ```
   cd ~/nacl-tutorial/0-prep
   cpp -I $HOME/local/gromacs-5.1.1/share/gromacs/top solution.top > solution.cpp.top
   cd ~/nacl-tutorial/5-md-nve
   ```
   > About the preprocessing of topology file, please read the [Prepare MD files](https://github.com/decond/decond/wiki#prepare-md-files) section.

11. Run `decond`  
   For each `md<i>`, we need `md-nve.log` and `md-nve.trr` to run `decond`. Once we have them, we can submit `decond` job for that `md<i>`.

   _e.g._ To submit the job for `md0`
   ```
   cd md0
   qsub run_decond.sh
   cd ..
   ```

12. Once all the `decond` jobs are finished, we should have `corr.c5` in each `md<i>` directory

   ```shell
   $ ls -1 md*/corr.c5
   md0/corr.c5
   md1/corr.c5
   md2/corr.c5
   md3/corr.c5
   md4/corr.c5
   md5/corr.c5
   md6/corr.c5
   md7/corr.c5
   md8/corr.c5
   md9/corr.c5
   ```

Now is time to proceed to the next part [[NaCl aqueous solution: Part 2. Analyzing|NaCl-aqueous-solution:-Part-2.-Analyzing]] to analyze the data.

> In practice, part 2 can be performed in parallel with part 1. That is, you can start to analyze the `corr.c5` files you currently have, and at the same time continue to produce more `corr.c5` to improve the final results.