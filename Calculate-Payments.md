The `calculatepayments.py` script calculates the distribution of WAVES and other airdropped tokens to leasers and the node owner. 

The script distributes rewards according to each leaser's share of WAVES leased for each mined block. It then calculates the necessary fees for sending the payments (adding 1 WAVES for safety) and checks if the node has enough WAVES and other tokens. 

If the node does not have sufficient WAVES balance, the script will stop with an error, and you will need to add WAVES to the node balance, either from your funds or by swapping tokens. 

The script has a dry-run mode; if you specify "Y", the script will simulate the calculation without saving data to the database.

Usage: `calculatepayments.py [dryrun: Y|N]`

When you complete the calculation, you can launch [sendpayments.py](send-payments)

# Did you already sent some payments?

If you already sent some payments you need to represent them in the database with a single entry as follows:

1. `sqllite (databasefile)`
2. `insert into waves_payments ( startblock, endblock, minedblock, summary, paymentlock, timestamp) values ( [start block of your payment], [end block of your payment], minedblocks, null, 'N', [payment date])`
3. CTRL+D

Example

if you made already 3 payments from 100000 to 101000, 101001 to 102000 and 102001 to 103000, you will add this entry:

`insert into waves_payments ( startblock, endblock, minedblocks, summary, paymentlock, timestamp) values ( 100000, 103000, 100, null, 'N', '2025-03-01 10:00:23');`

> Is not important if you don't remember minedblocks or the payment date but startblock and endblock should be correct.