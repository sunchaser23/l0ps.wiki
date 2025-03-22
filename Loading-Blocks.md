The first script to run is `block.py`, which loads and fetches data (fees, leases, and unleases) from the blockchain.

# First Usage

On its first use, specify the starting block as the block before the one where you received your first lease. For example, if your first lease was at block 230001, and you want to load 1000 blocks, you can run it as: 

`poetry run python block.py 230000 231000`

This process will load and analyze the blocks, adding information to the waves_blocks and waves_lease tables

# Normal usage

You can run the script as:

`poetry run python block.py`

The script will use as lastblock the maximum block saved on table waves_blocks and will load blocks up to the current height. If there are no records in the table waves_blocks it will start from block 1.

You can now launch [claimwavesdaolp.py](claiming-wavesdaolp)

  