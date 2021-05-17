### User Creation

1. Add user on head node
    * Steps here...
2. Add user on compute nodes
    * Copy 
3. Configure user
    * Selecting MPICH over OpenMPI
        * Create symlinks to mpich versions of mpi commands
          ```
          ln -s /usr/bin/mpicxx.mpich ~/.local/bin/mpicxx
          ln -s /usr/bin/mpiexec.mpich ~/.local/bin/mpiexec
          ln -s /usr/bin/mpirun.mpich ~/.local/bin/mpirun
          ln -s /usr/bin/mpif77.mpich ~/.local/bin/mpif77
          ln -s /usr/bin/mpif90.mpich ~/.local/bin/mpif90
          ln -s /usr/bin/mpifort.mpich ~/.local/bin/mpifort
          ```