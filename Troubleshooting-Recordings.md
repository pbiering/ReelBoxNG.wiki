# Issues with ReelBox recordings and vanialla VDR

In case of recordings are overtaken from original ReelBox they will be not proper recognized by vanilla VDR because of additional entries in the summary/index file.

The issue is caused by line starting with "H" - which is a mark for HD recordings in ReelBox world.

## Workaround on VDR side

Add patch to vanilla VDR to simply skip the 'H' and other tokens used by ReelBox instead of rejecting the summary/index file:

```
diff --git a/recording.c b/recording.c
index 17467e36..4e2e9391 100644
--- a/recording.c
+++ b/recording.c
@@ -503,6 +503,9 @@ bool cRecordingInfo::Read(FILE *f)
                        aux = strdup(t);
                        break;
              case '#': break; // comments are ignored
+             case 'H': break; // legacy REELVDR extension "isHD" ignored
+             case '!': break; // legacy REELVDR extension "isCompressed" ignored
+             case 'Z': break; // legacy REELVDR ignore overtaken
              default: if (!ownEvent->Parse(s)) {
                          esyslog("ERROR: EPG data problem in line %d", line);
                          return false;
```

## Permanently remove 'H' entry from recording info
* Stop VDR
* Run special script to remove 'H' lines from all recording info (TEST THIS FIRST on a sub directory)
```
# dry-run
find . -follow -type f -name info -o -name summary.vdr -o -name info.txt -o -name info | while read file; do if grep -q "^H$" "$file"; then echo "NOTICE: remove    'H' in file: $file (DRY-RUN)"; else echo "INFO  : not found 'H' in file: $file"; fi; done

# real-run
find . -follow -type f -name info -o -name summary.vdr -o -name info.txt -o -name info | while read file; do if grep -q "^H$" "$file"; then echo "NOTICE: remove    'H' in file: $file"; perl -pi.orig -e 's/^H\n$//' "$file"; else echo "INFO  : not found 'H' in file: $file"; fi; done
```

