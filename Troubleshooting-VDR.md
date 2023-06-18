# Channel Format Change VDR 2.4 -> 2.6

Problem: error message occurs: `ERROR: unknown parameter key 'A'` and also channel is not tuned in.

Root cause: channel format change, 'A' is dropped, 'C' is not required (0 by default)

Mass adjustment:

```
systemctl stop vdr
perl -pi.pre26 -e 's/:A0C0M256:/:M256:/g' /etc/vdr/channels.conf
systemctl start vdr
```