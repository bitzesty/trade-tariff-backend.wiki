# Synchronize

## Download & Apply

### Download

* Download all updates up until today for both CHIEF and TARIC. We only download updates since 6th of June 2012 for TARIC and 30th of June 2012 for CHIEF (as initial seed files cover measures before these dates). We only download updates for those days that we do not have entry in the database for (meaning no pending/applied/missing/failed entry for particular update type/day combo).
  * We notify tariff alerts list if there is no CHIEF or TARIC update for 3rd time in a row (missing_updates email).
  * We notify tariff alerts list if update cannot be written to file system due to permission errors (file_write_error email).
  * We mark update as failed if we retry downloading it for pre-set max retry count. If there are any failed updates, updates will not applied later. We send retry_count_exceeded email to tariff alerts list.
  * If we receive update with blank content we mark it as failed and send email (blank_update) to tariff alerts list.

### Apply

* Updates marked as failed present
  * Log error, send error email
* No updates marked as failed
  * Try applying updates
    * Errors occured while applying
      * Log error, send email
      * Revert everything back
      * Mark update as failed
    * No errors occured while applying
      * Log info message?
      * Send success email?

## Transform

* Updates marked as failed present
  * Log error, send error email
* No updates marked as failed
  * Process CHIEF records.
    * No errors occured while processing.
      * Log info message?
      * Send success email?
    * Errors occured while processing
      * Log error, send error email
      * Revert everything? Reload db snapshot..?