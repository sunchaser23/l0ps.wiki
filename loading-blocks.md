The first script you need to run is block.py for loading and fetching data (fees and leases/unleases) from the blockchain.

# First Usage

The first time you use it you should specify as startblock the previous block you received your first lease. So if you received your first lease at block 230000 and want to load 1000 blocks you can run it as 

`poetry run python block.py 230000 240000`

This will load and analyse the blocks and add information in the tables waves_blocks and waves_lease.

# Normal usage

You can run it as:

`poetry run python block.py`

The script will use as lastblock the maximum block saved on table waves_block and will load blocks up to the current height.

  