### Head Node Installation

1. Create disk image on a MicroSD cards (follow NVIDIA's [guide](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write))
2. Plug Ethernet, keyboard, mouse, and monitor into head node, then power on
3. Follow guided install setup on first boot
   * Choose head node's hostname (e.g. 'jet')
   * Choose a user name and password (remember for use on compute nodes as well)
4. Update system software
   * `sudo apt-get update`
   * `sudo apt-get upgrade`
5. Install additional software
   * GParted Partition Editor: `sudo apt-get install gparted`
   * Curl: `sudo apt-get install curl`
   * MPICH: `sudo apt-get install mpich libmpich12 libmpich-dev mpich-doc`
   * CMake: `sudo apt-get install cmake cmake-curses-gui cmake-data`
   * OpenGL stuff: `sudo apt-get install mesa-utils`
   * GLFW: `sudo apt-get install libglfw3 libglfw3-dev libglfw3-doc`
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

**NEXT>** [Compute Node Installation](Compute-Node-Installation)