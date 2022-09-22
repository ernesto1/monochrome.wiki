# Scripts
## Repository package updates
`dnf`, the fedora package manager is **periodically** queried for new packages if the system is **iddle**. Slow machines will appreciate this, since a dnf package lookup may bring the cpu to a crawl.

**n.b.** `dnf` is specific to **fedora** linux.  If you use a different distro, you will have to [update the script](https://github.com/ernesto1/monochrome/wiki#package-manager) to use your distro's package manager.

## Launcher script
This bash script was initially written to execute multiple conky scripts under a particular theme.  
It now provides the following features:

- Launching multiple conky scripts in a directory
- Selecting a monitor to run the conky configs on (multi monitor support)
- Silencing conky log output
- Making use of a layout override file to move conky windows around or prevent a specific conky from running

Run the `$ ~/conky/monochrome/launch.bash -h` command to see all the flags the script supports.
