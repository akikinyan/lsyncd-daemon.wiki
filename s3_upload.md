```
#!/bin/bash

echo "file ok"
date +"%Y/%m/%d %H:%M:%S"

# file check
ls -l $1
md5sum $1

# uuid
uuid=`cat /proc/sys/kernel/random/uuid`

# file upload
aws s3 cp $1 s3://atlasaz-outage-drawing-dev/ftpfiles/${uuid}.dat

exit 0
```