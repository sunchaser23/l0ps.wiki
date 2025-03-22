With the script `calculatepayments.py` we calculate how much WAVES and other 'airdropped' tokens are distributed to leasers and to node owner. 

The script distributes rewards accordingly to the share a leasers has for each mined block. Then it calculates the necessary fees to send the payments (adding 1 WAVES for safety) and check if the node has enough WAVES and other tokens. If the node has not enough WAVES balance the script will stop with an error and you will need to add WAVES to the node balance, either from your funds or by swapping some tokens.

The script has a dryrun mode, if you specify Y, the script will simulate only the calculation without saving data on the database.

Usage: `calculatepayments.py [dryrun: Y|N]`

