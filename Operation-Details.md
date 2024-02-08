## Automatic Operations

Backrest runs backups on your behalf. In addition to backup operations, backrest may run health operations. By default it will run:

 * Forget after every backup operation (unless retention policy is set to none in which case no snapshots are ever deleted).
 * Prune after forget operations and if enough time has passed since the last prune operation (typically 7 days).
 * Stats operation after backups if backrest determines that it should refresh the cached stats for the repo. This happens once every 200 operations OR if >10 GB have been added to the repo since the last stats operation.

### Retention Policy 

See the restic docs for details https://restic.readthedocs.io/en/v0.9.2/060_forget.html#removing-snapshots-according-to-a-policy 

A retention policy can be set to customize the retention behavior. Retention options are 

 * By count: in this mode backrest retains the last N backups.
 * By time: in this mode backrest buckets snapshots by time period and keeps a configured number of snapshots in each time bucket.

## Prune Policy

The prune policy is a concept introduced by backrest. This policy configures how often backrest will run prune operations on your behalf (only after a forget operation that removed a snapshot) and how much space backrest will attempt to free. 

Prune policy options are:

 * Max frequency days: specifies the minimum number of days between prune attempts. Note that a failed prune operation may still count against this limit, use "Clear Error History" to reset any failed operations.
 * Max unused 
    * Percent -- percentage of unused space allowed within a pack file. Setting this option will make backrest (restic under the hood) more aggressive about repacking pack files. This can save space at the cost of more bandwidth. For some providers with minimum billing periods and bandwidth charges (e.g. B2) an over-aggressive value may cost more.
    * Bytes -- a size in bytes of unused space allowed within a pack file.
