# Requirements
* working frontpanel (LED/LCD)
* ReelBox remote control unit
* if a key is pressed on the remote control unit, the blue LED "Remote" is blinking
* from source compiled binary: /opt/reel/sbin/reelbox-ctrld

# Preparation

Execute "magic" script to start the "reelbox-ctrld"

```
INFO  : reelbox-control.sh: called by: -bash with: setup_remote
INFO  : reelbox-control.sh: kernel module already loaded or compiled-in: 'uinput'
INFO  : reelbox-control.sh: call: /opt/reel/sbin/reelbox-control.sh start_pre
INFO  : reelbox-control.sh: called by: /bin/bash /opt/reel/sbin/reelbox-control.sh setup_remote with: start_pre
INFO  : reelbox-control.sh: test for plausible date of local clock
INFO  : reelbox-control.sh: wait for /dev/uinput to come ready
INFO  : reelbox-control.sh: waited 0 secs for /dev/uinput
INFO  : reelbox-control.sh: waited 0 secs for /var
INFO  : reelbox-control.sh: wakeup reason was: 00
INFO  : reelbox-control.sh: retrieve environment with 'reelbox-control.sh'
INFO  : reelbox-control.sh: called by: /bin/bash /opt/reel/sbin/reelbox-control.sh setup_remote with: print_daemon_args
INFO  : reelbox-control.sh: retrieve environment with 'reelbox-control.sh' done
INFO  : reelbox-control.sh: start 'reelbox-ctrld' with REEL_BOXCTRLD_ARGS="-f -d /dev/frontpanel -X udp:2003"
optarg: 'udp:2003'
INFO  : reelbox-control.sh: call: /opt/reel/sbin/reelbox-control.sh start_post
INFO  : reelbox-control.sh: called by: /bin/bash /opt/reel/sbin/reelbox-control.sh setup_remote with: start_post
INFO  : reelbox-control.sh: softlink rbfp0 with event device event12 (input=input13) successfully created
INFO  : reelbox-control.sh: start 'reelbox-ctrld' done
```

# Testing

## Test remote control unit events

```
evtest 
No device specified, trying to scan all of /dev/input/event*
Available devices:
/dev/input/event0:	Power Button
...
/dev/input/event12:	Reelbox Frontpanel Part I (VDR-Mode)
Select the device event number [0-12]: 12
Input driver version is 1.0.1
Input device ID: bus 0x12 vendor 0x0 product 0x0 version 0x1
Input device name: "Reelbox Frontpanel Part I (VDR-Mode)"
Supported events:
  Event type 0 (EV_SYN)
  Event type 1 (EV_KEY)
    Event code 2 (KEY_1)
...
    Event code 435 (KEY_EURO)
Key repeat handling:
  Repeat type 20 (EV_REP)
    Repeat code 0 (REP_DELAY)
      Value    250
    Repeat code 1 (REP_PERIOD)
      Value     33
Properties:
Testing ... (interrupt to exit)
```

Now press a key on the remote contol unit - following similar lines have to appear:

```
Event: time 1612106062.048467, type 1 (EV_KEY), code 2 (KEY_1), value 1
Event: time 1612106062.048467, -------------- SYN_REPORT ------------
Event: time 1612106062.048576, type 1 (EV_KEY), code 2 (KEY_1), value 0
Event: time 1612106062.048576, -------------- SYN_REPORT ------------
```

# VDR Key Mapping

Key mapping to VDR is done via special lines in /etc/vdr/remote.conf

Mapping line is: <prefix>.<reelbox-ctrld name> 0000000100010<3-hex-digit>

Example:
* Prefix: remote-pbfp0
* evtest shows: KEY_CHANNELUP
* lookup 3-hex-digit code
```
grep KEY_CHANNELUP /usr/include/linux/input-event-codes.h
#define KEY_CHANNELUP		0x192	/* Channel Increment */
```
* lookup reelbox name
```
grep KEY_CHANNELUP rb_control.c 
	{REEL_IR_PROGPLUS,	KEY_REPEAT,	"Channel+",	"",		KEY_CHANNELUP,	0},
```
Resulting entry for /etc/vdr/remote.conf:
```
remote-pbfp0.Channel+     0000000100010192
```
-> add this line (or take the template provided in the repository)