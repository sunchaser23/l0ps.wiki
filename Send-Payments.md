The `sendpayments.py` script is used to send payments to leasers.

The script loads data from the database, recalculates fees, and verifies the node's balance. If sufficient funds are available, it sends payments using a mass send transaction.

Upon successful payment, the script updates the database for the current payment ID.

The script includes a dry-run mode: if "Y" is specified, payments are not sent, and the database is not updated.

usage: `sendpayments.py [DRYRUN: Y|N]`