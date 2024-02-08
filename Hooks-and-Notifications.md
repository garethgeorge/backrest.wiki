Backrest supports hooks in response to operation lifecycle events e.g. in response to the commands it runs on your behalf.

Available event types are 

 * Any Error: any operation has failed.
 * Snapshot Start: the start of a backup operation (e.g. corresponds to a call to `restic backup`)
 * Snapshot End: the end of a backup operation (e.g. corresponds to `restic backup` completing). Note that Snapshot End will still be called if a backup failed.
 * Snapshot Error: an error occurred during a backup operation (e.g. `restic backup` returned a non-zero exit code OR invalid output).

Available notification services are 

 * Discord webhook
 * Gotify https://github.com/gotify/server 
 * Command (e.g. execute a shell script)

