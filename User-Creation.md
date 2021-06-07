### User Creation

1. Add user _newuser_ on head node
    * `sudo adduser newuser`
2. Add user _newuser_ on compute nodes
    * Copy the line in _/etc/passwd_, _/etc/shadow_, and _/etc/group_ for user from head node to compute node
        * Line in _/etc/passwd_ should look something like:

          `newuser:x:1001:1001:,,,:/home/newuser:/bin/bash`
        * Line in _/etc/shadow_ should look something like:

          `newuser:$6$IJGHrijwhgisjgsg$LLKSJNRgljkfsngl/jzsnfglLJKNFL/JKlwjfhg/:18064:0:99999:7:::`
        * Line in _/etc/group_ should look something like:

          `newuser:x:1001:`
    * Add user _newuser_ to groups audio, video, and gdm by running the following commands
        * `sudo usermod -a -G audio newuser`
        * `sudo usermod -a -G video newuser`
        * `sudo usermod -a -G gdm newuser`
3. Configure user
    * Create SSH Key and passwordless login
        * `ssh-keygen -t rsa -b 4096` (leave all fields blank)
        * copy ~/.ssh/id_rsa.pub to /.ssh/authorized_keys (should start with 'ssh-rsa' and end with username - leave off computer name)
    * Selecting MPICH over OpenMPI
        * Create symlinks to mpich versions of mpi commands
          ```
          ln -s /usr/bin/mpicxx.mpich ~/.local/bin/mpicxx
          ln -s /usr/bin/mpiexec.mpich ~/.local/bin/mpiexec
          ln -s /usr/bin/mpirun.mpich ~/.local/bin/mpirun
          ln -s /usr/bin/mpif77.mpich ~/.local/bin/mpif77
          ln -s /usr/bin/mpif90.mpich ~/.local/bin/mpif90
          ln -s /usr/bin/mpifort.mpich ~/.local/bin/mpifort
          ln -s /usr/bin/hydra_nameserver ~/.local/bin/hydra_nameserver
          ln -s /usr/bin/hydra_persist ~/.local/bin/hydra_persist
          ln -s /usr/bin/hydra_pmi_proxy ~/.local/bin/hydra_pmi_proxy
          ```