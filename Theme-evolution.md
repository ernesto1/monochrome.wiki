When I first started using linux back in 2005, I became facinated with widgets for monitoring your desktop.  At the time, selections were scarce and the only option was a framework called gDesklets.

gDesklets allowed users to create widgets for their desktop; many people built things for it but there was never any *cohesive theme* that would elegantily visualize your desktop.  You had bits and pieces that you could mix together but they never visually blended well.

Conky was a breakthrough when it came to monitoring.  In its raw form it catered to the *command line text crowd*.  I wanted to harness it to create stunning UI visuals,  the widget theme I would have loved to have back in 2005.

What follows is my journey into striving to create that visual eye candy to monitor a system.

# Proof of concept
## Into the conky worm hole
The general idea was for each device to have a "physical form" and it's state information to be shown within it.  For example:

- The laptop's battery would be a battery where you can see the energy being drained from it
- The download speed would be represented by an ethernet port and any download network traffic would be a graph flowing within it

![1st laptop](images/1366x768.1.png )

## Playing around with the lego pieces
Since each device was its own *lego block* with uniform size, you can easily experiment with the layout.

- Since my laptop only had two cores, the CPU block could be enhanced to show this detail
- To save monitor space the memory and swap usage blocks were merged into one.  After all they are very related.
- All disk and parition space usage details were put into a single row
- I start polishing the icons for wifi and memory

![2nd laptop](images/1366x768.2.png )

At a glance two things are becoming clear:

- The widgets are too big and taking too much space!
- Since red and green are complementary colors they draw your attention too much.  
The purpose of the theme was to remain on the background and only **subtlety call** your attention for things that require it.  Essentially I have to change the color scheme.

## The idea starts to mature
From the lessons learned we change things further:

- Instead of creating a sort of "panel" by putting the blocks together, each device would be its own icon.
- The **size** of the device icons were **reduced**.  Sub 100 pixels is a good size for my small laptop resolution of 1366x768px.
- Use of a **monochrome color scheme**.
- The **alignment** of graphs and bars drives the shapes and sizes of the icons that will contain them:
  - The square cpu graph aligns with all bars
  - The disk write graph aligns with all other rectangular graphs

![latest](https://github.com/ernesto1/monochrome/blob/master/images/screenshots/1366x768.png)

# Desktop mode
The desktop version become an extension of the original laptop theme.  Ideas from the laptop domain were carried over, now with more devices to track and screen real state to play with.
## The humble start
![screenshot](images/1920x1200.1.png)

## Redesigning the widgets for a desktop
We start by creating all the device icons fresh.  The idea was to go big since space is not so much of a concern before.

The connected/disconnected state of a USB devices would now be shown by the color grading of the icon.  Similar to an on/off light bulb.

![screenshot](images/1920x1200.2.png)

## Polishing the ideas
- Playing around with a left panel side bar
- Hard drive designs were reimagened for a more sophisticated look
- The scheme for displaying connected and disconnected USB devices was changed

![screenshot](images/1920x1200.3.png)

## First release to the public
The left side bar for displaying cpu and memory processes was dropped.  Your **eyes** have to **travel less** if all the CPU and memory information is nearby on the screen.

It was at this point that I release the conky theme for the first time on github.

![desktop 4th](https://github.com/ernesto1/monochrome/blob/39e825bf410eb5451bf38c181b0a3c59e75d111d/images/large-v04.png)

## Theme maturity
- Device images were resized in order to keep the height consistend across widgets.
- Preference for a panel to be a single level.  
Note the use of the bottom and right side of the screen for placing all the widgets.
- Some elements were removed in order to reduce the clutter, ex. disk partition icons were replaced for a simple text listing, the fedora icon was removed.
- USB device state scheme was changed again

![latest](https://github.com/ernesto1/monochrome/blob/master/images/screenshots/1920x1200.png)