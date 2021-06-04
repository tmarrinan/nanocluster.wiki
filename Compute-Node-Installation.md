### Compute Node Installation

1. Create disk image on a MicroSD cards (follow NVIDIA's [guide](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write))
2. Plug peripherals into head node, then power on
    * Connect keyboard, mouse, and monitor
    * Connect built-in Ethernet to port with Internet access
3. Follow guided install setup on first boot
    * Choose compute node's hostname (e.g. 'jet-01', 'jet-02', ...)
    * Use the same user name and password as chosen for the head node
4. Update system software
    * `sudo apt-get update`
    * `sudo apt-get upgrade`
5. Install additional software
    * NTP: `sudo-apt-get install ntp`
    * Curl: `sudo apt-get install curl`
    * MPICH: `sudo apt-get install mpich libmpich12 libmpich-dev mpich-doc`
    * CMake: `sudo apt-get install cmake cmake-curses-gui cmake-data`
    * Python Package Installer: `sudo apt-get install python-pip python3-pip`
    * OpenGL stuff: `sudo apt-get install mesa-utils`
    * GLFW: `sudo apt-get install libglfw3 libglfw3-dev libglfw3-doc`
    * Glad: run the following commands
        * `pip install glad`
        * `mkdir ~/glad`
        * `python -m glad --profile core --generator c --spec gl --out-path ~/glad`
        * `cd ~/glad`
        * `gcc -c -fPIC -I./include src/glad.c -o glad.o`
        * `ar rcs libglad.a glad.o`
        * `cd -`
        * `sudo mv ~/glad/include/glad /usr/local/include`
        * `sudo mv ~/glad/include/KHR /usr/local/include`
        * `sudo mv ~/glad/libglad.a /usr/local/lib`
        * `rm -rf ~/glad`
    * FreeType: `sudo apt-get install libfreetype6 libfreetype6-dev`
6. Switch from graphic mode to text-based mode
    * Run the following command
        * `sudo systemctl set-default multi-user.target`
    * Reboot
7. Set up NFS Client for _/home_ and _/data_
    * Move Ethernet to connect to local switch
    * Run the following commands
        * `sudo mkdir /data`
        * `sudo rm -rf /home/*`
    * Add the following lines to _/etc/fstab_ (change IP if necessary)
      ```
      10.0.0.1:/home /home nfs rsize=8192,wsize=8192,timeo=8,nolock 0 0
      10.0.0.1:/data /data nfs rsize=8192,wsize=8192,timeo=8,nolock 0 0
      ```
    * Manually configure IP to be on the same subnet
        * Edit _/etc/network/interfaces_

          change:
          ```
          source-directory /etc/network/interfaces.d
          ```
          to:
          ```
          source /etc/network/interfaces.d/*
          ```
        * Create file _/etc/network/interfaces.d/eth0_ with the following contents (change IP if necessary - each node must have unique IP)
          ```
          auto eth0
          iface eth0 inet static
              address 10.0.0.2
              netmask 255.255.255.0
              gateway 10.0.0.1
          ```
    * Reboot
    * Configure hostnames for compute nodes
        * Insert IP and name combos for head node and all other compute nodes to _/etc/hosts_ after localhost but before IPv6 capable hosts

          Example:
          ```
          127.0.0.1	localhost
          127.0.1.1	jet-01
          10.0.0.1        jet
          10.0.0.3        jet-02
          10.0.0.4        jet-03
          10.0.0.5        jet-04
          10.0.0.6        jet-05
          10.0.0.7        jet-06
          10.0.0.8        jet-07
          10.0.0.9        jet-08

          # The following lines are desirable for IPv6 capable hosts
          ::1     ip6-localhost ip6-loopback
          fe00::0 ip6-localnet
          ff00::0 ip6-mcastprefix
          ff02::1 ip6-allnodes
          ff02::2 ip6-allrouters
          ```
8. Configure passwordless SSH
    * Edit _/etc/pam.d/sshd_
        * Comment out 2 lines beginning with `session optional pam_motd.so` and line beinnging with `session optional pam_mail.so`
    * SSH from head node into compute node (adds node to list of known hosts)
        * Exit once successful
9. Configure root SSH for admin to perform priviledged clustershell commands
    * Run the following commands to set up root user
        * `sudo -i`
        * `exit`
        * `sudo passwd root` (use same password as head node)
    * Run the following commands to enable admin user to authenticate as root via SSH key
        * `su` (enter root password)
        * `mkdir /root/.ssh`
        * `cat /home/username/.ssh/id_rsa.pub >> /root/.ssh/authorized_keys` (where `username` is the admin's username)
        * `exit`
10. Configure DNS for shared Internet connection
    * Uncomment line starting with `#prepend domain-name-servers` from _/etc/dhcp/dhclient.conf_ and change server to '8.8.8.8' - line should look as follows
      ```
      prepend domain-name-servers 8.8.8.8;
      ```
    * Reboot
11. Setup NTP time client
    * Run `sudo dpkg-reconfigure tzdata`
        * Select 'None of the above' --> 'UTC'
    * Add the following to _/etc/ntp.conf_ to base time off of head node's clock (change IP if necessary)
      ```
      server 10.0.0.1 iburst
      ```
    * Remove the following lines in _/etc/ntp.conf_ by commenting out with a `#` character at the beginning of the line
      ```
      # Use servers from the NTP Pool Project. Approved by Ubuntu Technical Board
      # on 2011-02-08 (LP: #104525). See http://www.pool.ntp.org/join.html for
      # more information.
      #pool 0.ubuntu.pool.ntp.org iburst
      #pool 1.ubuntu.pool.ntp.org iburst
      #pool 2.ubuntu.pool.ntp.org iburst
      #pool 3.ubuntu.pool.ntp.org iburst
 
      # Use Ubuntu's ntp server as a fallback.
      #pool ntp.ubuntu.com
      ```
    * Restart NTP by running the following command
        * `sudo /etc/init.d/ntp restart`
12. Configure shared X server
    * Copy the line in _/etc/passwd_, _/etc/shadow_, and _/etc/group_ for user startup from head node to compute node
        * Line in _/etc/passwd_ should look something like:

          `startup:x:1001:1001:,,,:/home/startup:/bin/bash`
        * Line in _/etc/shadow_ should look something like:

          `startup:$6$IJGHrijwhgisjgsg$LLKSJNRgljkfsngl/jzsnfglLJKNFL/JKlwjfhg/:18064:0:99999:7:::`
        * Line in _/etc/group_ should look something like:

          `startup:x:1001:`
    * Add startup user to groups audio, video, and gdm by running the following commands
        * `sudo usermod -a -G audio startup`
        * `sudo usermod -a -G video startup`
        * `sudo usermod -a -G gdm startup`
    * Automatically log in startup on boot
        * Run command `sudo systemctl edit getty@tty1` and add the following to edit the default text terminal's configuration
          ```
          [Service]
          ExecStart=
          ExecStart=-/sbin/agetty -a startup --noclear %I $TERM
          ```
    * Reboot
13. Add CUDA to all users' environments
    * Edit _/etc/environment_
        * Add `:/usr/local/cuda/bin` to end of PATH
        * Add line `LD_LIBRARY_PATH="/usr/local/cuda/lib64"`

***