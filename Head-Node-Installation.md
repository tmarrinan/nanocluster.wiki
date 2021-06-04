### Head Node Installation

1. Create disk image on a MicroSD cards (follow NVIDIA's [guide](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write))
2. Plug peripherals into head node, then power on
    * Connect keyboard, mouse, and monitor
    * Connect built-in Ethernet to local network switch
    * Connect USB to Ethernet adapter to port with Internet access
3. Follow guided install setup on first boot
    * Choose head node's hostname (e.g. 'jet')
    * Choose a user name and password (remember for use on compute nodes as well)
4. Update system software
    * `sudo apt-get update`
    * `sudo apt-get upgrade`
5. Install additional software
    * GParted Partition Editor: `sudo apt-get install gparted`
    * NFS Server: `sudo apt-get install nfs-kernel-server`
    * Persistent IP Tables: `sudo apt-get install iptables-persistent` 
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
    * Clustershell: `sudo apt-get install clustershell`
6. Move _/home_ to SSD and create _/data_
    * Plug in SSD (via USB to SSD adapter)
    * Open GParted Partition Editor
        * Select GParted -> Devices -> /dev/sda
        * If prompted, create a master boot record in gpt format
        * Click the + button (Create a new partition in the slected unallocated space)
        * Set New size to desired size of _/home_ (e.g. 256000)
        * Set File system to ext4
        * Click Add
        * Select the remaining unallocated space and click the + button again
        * Size should be the rest of the available space
        * Set File system to ext4
        * Click Add
        * Click the checkmark (Apply All Operations)
        * Close Gparted Partition Editor
    * Run the following commands
        * `sudo mkdir -p /srv/home` &emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&nbsp; make temporary home directory for SSD at _/srv/home_
        * `sudo mount /dev/sda1 /srv/home` &emsp;&emsp; mount the SSD
        * `sudo cp -aR /home/* /srv/home/` &emsp;&emsp; copy _/home_ to temporary _/srv/home_
        * `sudo rm -rf /home/*` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&nbsp; delete old _/home_
        * `sudo umount /srv/home` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&nbsp; unmount SSD
        * `sudo rm -rf /srv/home` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;&nbsp; delete temporary _/srv/home_
        * `sudo mount /dev/sda1 /home` &emsp;&emsp;&emsp;&emsp; mount SSD to _/home_ (current boot only)
        * `sudo mkdir /data` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; make _/data_ dir for second SSD partition
        * `sudo mount /dev/sda2 /data` &emsp;&emsp;&emsp;&emsp; mount SSD to /data (current boot only)
    * Make changes permanent
        * Copy UUID for SSD /dev/sda1 partition: `sudo blkid /dev/sda1`
        * Add the following line to _/etc/fstab_ (replace UUID with what was copied for /dev/sda1)
          ```
          UUID=e087e709-20f9-42a4-a4dc-d74544c490a6   /home   ext4   defaults   0   2
          ```
        * Copy UUID for SSD /dev/sda2 partition: `sudo blkid /dev/sda2`
        * Add the following line to _/etc/fstab_ (replace UUID with what was copied for /dev/sda2)
          ```
          UUID=e087e709-20f9-42a4-a4dc-d74544c490a6   /data   ext4   defaults   0   2
          ```
    * Reboot
    * Verify SSD partitions mount properly
        * `df -l` &emsp; ensure /dev/sda1 and /dev/sda2 are mounted on _/home_ and _/data_
7. Set up NFS Server
    * Edit local switch settings (may choose different subnet if desired)
        * Disable DHCP mode
        * Set IP Address to 10.0.0.239
        * Set Subnet to 255.255.255.0
        * Set Gateway Address to 10.0.0.254
    * Add the following lines to _/etc/exports_ (change IP to subnet of switch if necessary)
      ```
      /home    10.0.0.0/24(rw,fsid=0,no_root_squash,no_subtree_check,sync)
      /data    10.0.0.0/24(rw,fsid=1,no_root_squash,no_subtree_check,sync)
      ```
    * Run the following commands
        * `sudo systemctl start nfs-kernel-server.service`
        * `sudo update-rc.d nfs-kernel-server enable`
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
        * Create file _/etc/network/interfaces.d/eth0_ with the following contents (change IP if necessary)
          ```
          auto eth0
          iface eth0 inet static
              address 10.0.0.1
              netmask 255.255.255.0
          ```
        * Create file _/etc/network/interfaces.d/eth1_ with the following contents
          ```
          auto eth1
          iface eth1 inet dhcp
          ```
    * Reboot
    * Configure hostnames for compute nodes
        * Insert IP and name combos for all compute nodes to _/etc/hosts_ after localhost but before IPv6 capable hosts

          Example:
          ```
          127.0.0.1	localhost
          127.0.1.1	jet
          10.0.0.2        jet-01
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
    * Run the following command
        * `ssh-keygen -t rsa -b 4096` &emsp; just press 'Enter' to all prompts
    * Remove the hostname at end of _~/.ssh/id_rsa.pub_
        * Should go from user@host to just user
    * Copy _~/.ssh/id_rsa.pub_ to _~/.ssh/authorized_keys_
    * Edit _/etc/pam.d/sshd_
        * Comment out 2 lines beginning with `session optional pam_motd.so` and line beinnging with `session optional pam_mail.so`
9. Configure root SSH for admin to perform priviledged clustershell commands
    * Run the following commands to set up root user
        * `sudo -i`
        * `exit`
        * `sudo passwd root` (choose password)
10. Setup Internet Connection Sharing
    * Run the following commands to share Internet connection with compute nodes
        * `sudo iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE`
        * `sudo iptables -A FORWARD -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT`
        * `sudo iptables -A FORWARD -i eth0 -o eth1 -j ACCEPT`
        * `sudo sh -c 'iptables-save > /etc/iptables/rules.v4'`
    * Reboot
11. Setup NTP time server
    * Run `sudo dpkg-reconfigure tzdata`
        * Select 'None of the above' --> 'UTC'
    * Add the following to _/etc/ntp.conf_ to provide your current local time as a default should you temporarily (or permanently) lose Internet connectivity
      ```
      server 127.127.1.0
      fudge 127.127.1.0 stratum 10
      ```
    * Restart NTP by running the following command
        * `sudo /etc/init.d/ntp restart`
12. Create a dummy account (_startup_) for compute nodes that will automatically log in and start X
    * Run the following commands
        * `sudo adduser startup` &emsp; choose a password (can leave other fields blank)
        * `su startup` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp; enter startup's password
        * `touch ~/.Xauthority`
        * `chmod 644 ~/.Xauthority`
        * `exit`
    * Add the following at the end of startup's .bashrc (_/home/startup/.bashrc_)
      ```
      # Start X Server if no DISPLAY
      if [ -z "$DISPLAY" ]
      then
        DISPLAY=:0.0 glxinfo > /dev/null 2>&1
        if [ $? -ne 0 ]
        then
          echo "starting new x server at :0.0" > .xout.log
          startx -- :0 > /dev/null 2>&1 &
          sleep 5
          DISPLAY=:0.0 xhost + >> .xout.log 2>&1
        else
          echo "connecting to existing x server at :0.0"
        fi
        export DISPLAY=:0.0
      else
        echo "already configured for x server at $DISPLAY"
      fi
      ```
13. Add CUDA to all users' environments
    * Edit _/etc/environment_
        * Add `:/usr/local/cuda/bin` to end of PATH
        * Add line `LD_LIBRARY_PATH="/usr/local/cuda/lib64"`

***

**NEXT>** [Compute Node Installation](Compute-Node-Installation)