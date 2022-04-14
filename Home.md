# Items to configure
These are the particular settings you may need to tweak in order to customize this conky configuration to your particular linux distribution/system.
## Network devices
Each linux distribution follows a different convention for naming their network devices.  Even Fedora at some point change their own convention.  Conky requires the **name of your wifi and/or ethernet card** in order to monitor its usage.

Run the `netstat` command to find out what your device names are:

```
$ netstat -i
Iface             MTU    RX-OK RX-ERR RX-DRP RX-OVR    TX-OK TX-ERR TX-DRP TX-OVR Flg
enp6s0           1500        0      0      0 0             0      0      0      0 BMU
lo              65536       27      0      0 0            27      0      0      0 LRU
virbr0           1500        0      0      0 0             0      0      0      0 BMU
wlp4s0           1500    10041      0      0 0          7473      0      0      0 BMRU
```
On Fedora 32, `enp6s0` is my ethernet card and `wlp4s0` is my wifi.  

If you are not familiar with your distribution's naming convention, you can just plug the available values into the conky config until you see the network monitors registering activity for the right device.

## Package manager
The `dnfPackageLookup.bash` script uses Fedora's package manager `dnf` in order to query the repositories and check for new packages.

If you use a different linux distribution, you will have to update this script to use your distro's package manager instead.

Lines to change:

- [Call to package manger app](https://github.com/ernesto1/monochrome/blob/master/dnfPackageLookup.bash#L40) to retrieve new packages info
- [REGEX expression](https://github.com/ernesto1/monochrome/blob/master/dnfPackageLookup.bash#L41) used to parse the new packages text file and count the number of new updates
- [Formatting](https://github.com/ernesto1/monochrome/blob/master/dnfPackageLookup.bash#L48) done to print the package information in conky

## hard drive i/o
The hard disk conky requires
- The device name, ex. `/dev/sdc`
- The mount point of each partition within the disk, ex. `/media/movies`

You can run the `df -h` command to find these details, below is a simplified output of this command

```
$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   26G   22G  55% /
/dev/sda3       289G  119G  156G  44% /home
/dev/sdc        2.7T  2.1T  541G  80% /media/photos  < a partition's mount point under /dev/sdc
/dev/sdc        2.7T  1.1T  1.6T  41% /media/movies  < a partition's mount point under /dev/sdc
```
Alternatively you could use *gnome disks* to get these details.  
If your disk has multiple partitions, you will have to add each individual partition entry into the configuration.

## USB drives
The configuration for the different USB devices requires the mount point your distribution uses when you plug the device in.

Fedora 32 places the mount point in the `/run/media/<user>` folder.  Where `<user>` is your user id.  My USB thumbdrive for example, is mounted under `/run/media/ernesto/sandisk`.  The `df` command explained in the prior section can help you with this.

You have to **configure** the proper **mount point for each** of your USB devices.

## Multi monitor setups
If you run a multi monitor setup, the window compositor that you use (x11 or wayland) will influence on what monitor conky will be displayed.

If you **alternate between** these two compositors, you will have to change the monitor configuration accordingly.  Unfortunately there is no way to "permanently assign" a monitor for conky to use. 

The `xinerama_head` property tells conky on what monitor to show up.  Values start from 0, ex. 0,1,2,3.  
Depending on the compositor, these values have a different interpretation.

Compositor|Value interpretation
----------|------
x11|0 is the primary monitor
wayland|Monitor values are assigned based on their position from left to right, ex. left monitor is 0, right monitor is 1.

You will have to experiment with these values to see what works for your setup.

### Selecting the monitor from the launch script
The launch script allows you to select what monitor you would want conky to run on.  Just use the `--monitor` flag, example:

```
$ ~/conky/monochrome/launch.bash --laptop --monitor 1
```
This will launch conky on monitor 1