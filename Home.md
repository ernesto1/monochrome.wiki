# Items to configure
## Network devices
Each linux distribution has a different convention for naming their network devices.  Even Fedora at some point change their own convention.  Conky requires the name of your wifi and/or ethernet card in order to monitor its usage.

Run the `netstat` command to find out what your device names are:
```
$ netstat -i
Iface             MTU    RX-OK RX-ERR RX-DRP RX-OVR    TX-OK TX-ERR TX-DRP TX-OVR Flg
enp6s0           1500        0      0      0 0             0      0      0      0 BMU
lo              65536       27      0      0 0            27      0      0      0 LRU
virbr0           1500        0      0      0 0             0      0      0      0 BMU
wlp4s0           1500    10041
```
`enp6s0` is my ethernet card and `wlp4s0` is my wifi.  If you are not familiar with your distribution's naming convention, you can just plug the available values into the conky config until you see the network monitors registering activity for the right device.

## USB drives
...