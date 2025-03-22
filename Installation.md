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

`{`
    `"waves": {`\\
        `"chain" : "T",`\\ 
        `"node": "http://127.0.0.1:6869/",`
        `"generatoraddress": "3M....g",`
        `"generatoralias": "",`
        `"nodeownerbeneficiaryaddress": "3N...C",`
        `"pk": "G...Q",`
        `"claimwavesdaolpdappaddress" : "3M...Hhx",`
        `"percentagetodistribute": "95",`
        `"airdrops": {`
                `"unit0": {`
                        `"assetid": "D...6",`
                        `"enabled": true,`
                        `"decimals": 8`
        `},`
                `"wavesdaolp": {`
                        `"assetid": "m...M",`
                        `"enabled": true,`
                        `"decimals": 8`
        `}`
   `}`
 `},`
  `"database": "wavespayments.db"`
`}`

chain: M for Mainnet, T for Testnet
node: the url for the node server you will use


