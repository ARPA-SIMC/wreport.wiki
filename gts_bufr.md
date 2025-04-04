This page documents the issues and tricks related to the management a full set of GTS BUFR with the wreport/dballe/arkimet/bufr2netcdf software suite.

## Description of the dataset ##

The data obtained so far from GTS include about 50000 small files per day, with a total amount of the order of 300 MB. Every file contains strictly a single bufr message surrounded by the so-called GTS header and its corresponding footer. The contents of the header partly coincides with the file name.

Data are downloaded by ftp in incremental batches, at the moment every 30 minutes, for practical applications a shorter delay (~10 minutes) is required, however the overhead of the ftp protocol with many small files may pose limits on the download frequency.

The big amount of daily files makes it unpractical to keep these data in a filesystem hierarchy, it would be reasonable to dispatch them to one or more arkimet datasets.

Despite the fact that data are not enormous in size, the big fragmentation of the dataset generates performance issues trying to import into an arkimet dataset every single file.

## Purpose of the exercise ##

1. Ability to decode without errors most of the messages available on the GTS
2. Ability to efficiently archive them with arkimet avoiding duplicates and with the possibility to retrieve data at least by observation category, reference time and geographical area
3. Ability to interpret most of the data in the dballe data model

## GTS header ##

The GTS header does not contain information useful for the intended purposes, it is correctly skipped by `wrep` command (and presumably by the wreport API) and by `arki-scan`. Only `dbamsg` command requires `-t bufr` as an additional option in order to recognize the file.

The GTS header can be stripped with the command `dbamsg cat -t bufr --index 0 in.BIN > out.bufr`, but this is probably not necessary.

TODO: Find a thorough documentation of the GTS header format. Verify whether the current management of the header (seek up to `BUFR` string) does not create performance issues.

## Missing tables ##

Many messages generate an error due to missing tables, e.g.

```
IOBB18KWNB182000.BIN:21:BUFR table for center 9:0 table 0:35:0 not found
```

All or most of these cases have to be tracked and, if the error is real, the corresponding table(s) will have to be included in wreport, this is a boring but probably not difficult task.

## Subsets ##

Wreport correctly manages messages with subsets (i.e. array of messages with a common BUFR header). However, when messages with subsets are archived, arkimet cannot generate usable metadata for them because, by definition, arkimet considers each message as an atomic unit, and since the different subsets may have different reference time or different coordinates (the latter is usually the case for GTS), the multi-subset messages cannot be assigned uniqe metadata for the features that differ among subsets.

A workaround is to split the messages by subset, with a few lines of python code using `eccodes`:

```
#!/usr/bin/python3
import sys, os
from eccodes import *

infile = sys.argv[1]
if len(sys.argv) > 2:
    outpref = sys.argv[2]
else:
    outpref=""
infiles = os.path.basename(infile)

# open BUFR file
fin = open(infile, 'rb')
# get handle for message
bufr = codes_bufr_new_from_file(fin)
 
nsubs = codes_get(bufr, 'numberOfSubsets')
for subs in range(nsubs):
    clone_id = codes_clone(bufr)

    codes_set(clone_id, 'unpack', 1)
    codes_set(clone_id, 'extractSubset', subs+1)
    codes_set(clone_id, 'doExtractSubsets', 1)
 
    outfile = f"{outpref}{infiles}.{subs+1}.bufr"
    fout = open(outfile, 'wb')

    # write the cloned message to a file
    codes_write(clone_id, fout)
```

this allows to have separate messages indexable by coordinate at the cost of altering the original files and further increasing the fragmentation of the input data. Is this practice acceptable? Other proposals? It could be useful to create an integrated python script that splits the subsets and performs arki-scan through arkimet python API in order to work in memory and not create the split files.

At an intepretation level, dballe correctly interprets the subsets in the message as distinct data and it does not require any workaround.

## Mobile stations without detection of the dballe ident metadatum ##

Some messages (presumably related to surface drifting buoys) use a "platform" identifier which is not foreseen in the dballe interpretation as the `ident` metadatum:

```
001087 WMO MARINE OBSERVING PLATFORM EXTENDED IDENTIFIER(NUMERIC): 6200079
```
thus they are not fully indexed as mobile stations and they have only a low-resolution coordinate metadatum, generating many duplicates and the inability to retrieve a specific platform. Other cases may be present. These types of observations should be tracked, their templates identified and interpreted correctly by dballe.

## Performance issues ##

Due to the big fragmentation of the dataset, a separate `arki-query` for each single message is not sustainable. A strategy for aggregating the messages somehow, in blocks or back in a stream, or any other trick, should be evaluated in order to reduce database commits, filesystem  syncs and any other slowdown in the scan and import phase, still (possibly) allowing dataset queries on the same segment.


