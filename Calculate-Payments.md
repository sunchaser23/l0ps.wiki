The `calculatepayments.py` script calculates the distribution of WAVES and other airdropped tokens to leasers and the node owner. 

The script distributes rewards according to each leaser's share of WAVES leased for each mined block. It then calculates the necessary fees for sending the payments (adding 1 WAVES for safety) and checks if the node has enough WAVES and other tokens. 

If the node does not have sufficient WAVES balance, the script will stop with an error, and you will need to add WAVES to the node balance, either from your funds or by swapping tokens. 

The script has a dry-run mode; if you specify "Y", the script will simulate the calculation without saving data to the database.

Usage: `calculatepayments.py [dryrun: Y|N]`

When you complete the calculation, you can launch [sendpayments.py](send-payments)
