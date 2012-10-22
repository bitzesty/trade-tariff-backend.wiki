
# Synchronize

## Download & Apply

### Download

* Try downloading all updates up until today & try redownload failed updates(?)
  * If any errors occur while downloading retry until retry_count is reached and then mark as failed.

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