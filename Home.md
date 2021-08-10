# Items to configure
These are the particular settings you may need to tweak in order to customize this conky configuration to your particular distribution/system.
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
In Fedora 32, `enp6s0` is my ethernet card and `wlp4s0` is my wifi.  

If you are not familiar with your distribution's naming convention, you can just plug the available values into the conky config until you see the network monitors registering activity for the right device.

## Package manager
The `dnfPackageLookup.bash` script uses Fedora's pacakge manager `dnf` in order to query the repositories and check for new packages.

If you come from a different distro, you will have to update this script to use your distro's package manager instead.

## USB drives
The configuration for the different USB devices requires the mount point your distribution uses when you plug the device in.

Fedora 32 places the mount point in the `/run/media/<user>` folder.  Where `<user>` is your user id.  My USB thumbdrive for example, is mounted under `/run/media/ernesto/sandisk`.

You have to **configure** the proper **mount point for each** of your USB devices.