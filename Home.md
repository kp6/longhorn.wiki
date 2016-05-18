# Backup and restore 
## Summary
Current backup approach is to use "point in time" volume data state (choice A. below) with chunks at the backup location.
See below for more details.

## Details
Requirements:
- Backup types:
 - full (slow backup, fast restore)
 - incremental (fast backup, slow restore)
 - differential (semi fast backup, slow restore)

Questions:
- Which backup types do we need first?
 - at least full and incremental
 - initially with limited flexibility: the first is always full and then the rest is incremental
- Think of backup types and requirement choices A/B below
- How much of the convoy backup implementation can be reused and to what degree it should drive our design?

Requirement choices:
- A. Backup volume point in time data state.
 - Requires folding/diff like multi- snapshot data resolution logic to produce full/diff/inc data state
- B. Backup entire volume state: selected snapshot files (entire snapshot chain from root to target snapshot)
 - selected snapshot files are encoded as-is

Full Backup actions:
- take a snap;
- resolve volume content against the snap (A. only);
- encode the content

Incremental backup actions:
- find the last backed up snap (base);
- take snap (target);
- produce content diff of target against against base (A. only) 
- encode
- remove stale snapshots? keep last two backup snaps?

Storage granularity choices:

G1.
- chunky: something like 2MB chunk per file
 - dedupe friendly 
 - some sparseness granularity loss
  - binary state is lost: this makes using backup to save and restore volume state impossible to reproduce/resolve issues 
 - more file management 
 - is there any significant advantage if using chunks?
  - simpler backup and cleanup scheme: incremental with periodic GC

G2.
- whole: 
 - just two files with metadata and data per snapshot 
 - dedupe may be more involved but not necessarily: the hashes of internal sparse intervals will go into the metadata 
 - if we consider say S3 for backup and its bucket size limit of 5TB we may need to split files anyway

Notes: 
- A or B:
 - both approaches above require sparse data/metadata encoding
 - ... and decoding for restore
 - B. seems simpler 
 - B. has a nice property of binary equivalence to backup/reproduce issues
 - A. produces minimal churn at backup location with incremental backup and cleanup scheme

- it looks like we might need a concept of backup related snapshot as opposed to user induced (for other reasons: say, revert). The reason is to have a snapshot reference for incremental backup. Otherwise we would need to read the backup data to serve as a base.
