The image must be a raw dd image a raw disk file, or a forensic image mounted for instance using ewfmount or similar. You will need read access to the image file, and write access to the directory for output files.

## cPTS
`./cPTS <disk image location> <timestamp size> <search threshold> <number of timestamps that should be the same> [min date] [max date] [-t]`
***

`./cPTS Ext4AttrNowNTFS.dd 4 12 2`

Parses the raw image file for closly co-located timestamps, in this case with a timestamp that is 4 bytes in size, using a threshold of 12 bytes. You will get a hit when the tool found 2 timestamps within this particular set of timestamps that are equal, and the location of the timestamp is recorded. The output is saved in the file cPTS.txt

`cPTS Ext4AttrNowNTFS.dd 4 12 2 2008-01-01-12-00-00 2020-01-01-12-00-00 -t`
***
Same as previous, but this time it only includes time range from the 1th of January 2008 to 1th of January 2020. This feature is important when investigating a incident, and it will even result in less false positives. 

### Limitations of the cPTS
Currently it works only for raw images that are larger than 1 GiB. We will fix this issue in the future.

## Semantic parser for Ext4
`python3 ext4Parser.py cPTS.txt  Ext4AttrNowNTFS.dd 0 4096`

The output is saved in the files ExtResult.txt and ExtResults.csv. The parameter 0 hear means that the Ext4 partition starts on byte offset 0. The 4096 means that the block size is 4096 bytes,

## Semantic parser for Ext4, including statistics
`python3 ext4ParserCSVDFRWSTesting.py cPTS.txt  Ext4AttrNowNTFS.dd 0 4096`

The output is saved in the files ExtResult.txt and ExtResults.csv, but the latter have 3 extra columns at the end. The codings in these columns are: -1= real inode not found as extended attribute, 0 = a false positive (for example us miscalculating the estimated inode number), 1 = True positive, matching real inode
***
This script only gives statistics if the image Ext4AttrNowNTFS or expExt4Attr.dd file is used, because they include the real inode number as an extended attribute saved within each inode record for the 25000.txt file and the 50 directories we created. The other images do not have this attribute. 
***
We used this output to record precision and recall.

## Semantic parser for NTFS
`python3 ntfsParser.py cPTS.txt ntfsexfat.dd`

The output is saved to the file NTFSResults.txt. In a future version we will also add a csv file, as we did in the Ext4 parser.

