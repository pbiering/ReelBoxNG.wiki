# Installation

Make sure that following libraries are existing on the system
- libglcdgraphics.so.2 (package: glcdgraphics)
- libglcddrivers.so.2 (package: glcddrivers)

For compilation, related devel packages are also required

If not provided, check here for source code: http://projects.vdr-developer.org/projects/graphlcd

# Frontpanel reachable via serial

## Preparation

Execute "magic" script to prepare frontpanel by specifying serial port, here "/dev/ttyS0"

```
/opt/reel/sbin/reelbox-control.sh setup_frontpanel /dev/ttyS0
INFO  : reelbox-control.sh: called by: -bash with: setup_frontpanel /dev/ttyS0
INFO  : reelbox-control.sh: create softlink: /dev/frontpanel -> /dev/ttyS0
INFO  : reelbox-control.sh: retrieve and store capabilities: /dev/.frontpanel.caps
INFO  : reelbox-control.sh: retrieved capabilities of /dev/frontpanel: AVR USB 
INFO  : reelbox-control.sh: capabilities containing AVR for device: /dev/ttyS0
INFO  : reelbox-control.sh: trigger 'start' for LEDs and frontpanel
INFO  : reelbox-control.sh: LED action: on ALL (-setledbrightness 8 -setled 15)
```
All 3 LEDs turned on (hopefully)

## Retrieve capability

Note: display of AVR is a must-show for serial connected LCD
```
/opt/reel/sbin/reelfpctl -capability
AVR USB 
```

## Retrieve firmware version
```
/opt/reel/sbin/reelfpctl -getversion
01 20
```

## Display check "reelbox"

If successful, the access to the frontpanel via softlink /dev/frontpanel is working well!

### Display a picture using "reelboxfpctl" binary

```
/opt/reel/sbin/reelfpctl -showpnm /opt/reel/share/images/image-128x64-reelboxng-start.pbm
```
Has to display a picture containing "Start"

### Display a text using "reelboxfpctl" binary

```
/opt/reel/sbin/reelfpctl -toptext HelloReelBoxNG
```
Has to display the text "HelloReelBoxNG" left/top oriented on the LCD

# Frontpanel reachable by graphlcd

## Check configuration in /etc/graphlcd.conf

Serial port "Device" has to match the one from above

```
[st7565r-reel]
# st7565r driver
#  This is a driver module for the ST7565R based Reelbox frontpanel LCD
#  Default size: 128 x 64
Driver=st7565r-reel
Device=/dev/ttyS0
Brightness=100
Contrast=80
```

## Display check "graphlcd"

### Display test pattern on LCD

```
/usr/bin/lcdtestpattern -c/etc/graphlcd.conf -d st7565r-reel
```
Has to display test pattern sequence


### Display a picture using graphlcd's "showpic" binary

```
/usr/bin/showpic -c /etc/graphlcd.conf -d st7565r-reel  /opt/reel/share/images/image-128x64-reelboxng-shutdown.pbm
```

Has to display a picture containing "Shutdown"

### Display text using graphlcd's "showtext" binary

```
/usr/bin/showtext -c /etc/graphlcd.conf -d st7565r-reel -e "utf-8" -f fnt:/usr/share/vdr/plugins/graphlcd/fonts/f8b.fnt HelloGraphLCD
```
Has to display the text "HelloGraphLCD" left/top oriented on the LCD
