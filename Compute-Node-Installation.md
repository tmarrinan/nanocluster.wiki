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
   * Curl: `sudo apt-get install curl`
   * MPICH: `sudo apt-get install mpich libmpich12 libmpich-dev mpich-doc`
   * CMake: `sudo apt-get install cmake cmake-curses-gui cmake-data`
   * OpenGL stuff: `sudo apt-get install mesa-utils`
   * GLFW: `sudo apt-get install libglfw3 libglfw3-dev libglfw3-doc`
6. Switch from graphic mode to text-based mode
   * Run the following command
      * `sudo systemctl set-default multi-user.target`
   * Reboot
7. Set up NFS Client for _/home_ and _/data_
   * Move Ethernet to connect to local switch
   * Run the following commands
      * `sudo mkdir /data`
      * `sudo rm -rf /home/*`
   * Add the following lines to _/etc/fstab_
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
8. Configure 