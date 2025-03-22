# Install python
Please refer to the installation instructions for your specific OS

# Install poetry
l0ps uses Poetry to handle project dependencies and manage virtual environments.
To install poetry, please refer to the instructions [here](https://python-poetry.org/docs/#installation)

# Install sqlite3
Please refer to the installation instructions for your specific OS

# Initialize Database
Type `sqlite3 wavespayments.db`
Type `> .read install.sql`

=> if you type `.schema` you should see some tables descriptions.

press CTRL+D to exit

# Clone repository and Install dependencies
Clone this repository in a directory called l0ps.
type `cd l0ps`
To install dependencies, type `poetry install --no-root` 

# Configure
type `cp config.sample.json config.json`
edit `config.json` as follows:

**chain**: M for Mainnet, T for Testnet  
**node**: the url for the node server you will use (ex: http://127.0.0.1:6869/)  
**generatoraddress**: the address of your node (ex: 3P...)  
**generatoralias**: the  of your node (ex: waveslease)  
**nodeownerbeneficiaryaddress**: the wallet address where the node rewards will be sent  
**pk**: the node private key  
**claimwavesdaolpdappaddress**: the DAPP address of the WAVESDAOLP contract   
**percentagetodistribute**: how much percentage to rewards you want to distribute to your leasers (ex: 95)  
**airdrops**: add an entry for each tokens (UNIT0, WAVESDAOLP ecc) you want to distribute. For each one of these tokens you will need to specify:  
* assetid: the token asset id  
* enabled: true = it will be distributed, false = it won't be distributed  
* decimals: decimals of the token (ex: 8)  

**database**: specify the database file (ex: wavespayments.db)

> Note: config.json it's ignored in .gitignore and will not ends in repository. If you will fork this project be careful to never commit config.json into the repository!


