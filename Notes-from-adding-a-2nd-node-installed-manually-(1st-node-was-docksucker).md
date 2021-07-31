## IMPORTANT TAKE A BACKUP

1. Backup arrangodb for the first node (to be safe)
2. Backup entire /root/.origintrail_noderc folder, this is also for your first node. This contains your system.db which the 2nd node will happily delete/overwrite if you're unlucky like me

### Find your ArrangoDB password
1. `find / -name arango.txt` you should get 1 hit for this file
2. Use the cat command to view the password and save a copy to your password manager or in a notepad for later use

### Setup 2nd Systemd service
1. `cd /lib/systemd/system`
2. `cp otnode.service sally.service`
3a. `nano sally.service`, So instead of /ot-node/ it was /sally/
3b. I also changed this line to be (notice configDir at the end): ExecStart=/usr/bin/node --max-old-space-size=2048 ot-node.js --configDir /sallyconfig/
4. `systemctl enable sally`

### Setup 2nd node folder (part 1)
1. `cd /`
2. `mkdir /sally`
3. `git clone -b release/mainnet https://github.com/OriginTrail/ot-node.git .` 
4. `npm install`

### Setup 2nd node folder for your config (this is the 2nd node equivalent to `/root/.origintrail_noderc/`, note: this is a folder, not a file. It will contain things like your system.db)
1. `cd /`
2. `mkdir /sallyconfig`

### Setup 2nd node folder (part 2)
1. `cd /sally`
2. Setup the .origintrail_noderc file (`nano .origintrail_noderc`)
**See example below, the database name needs to be changed lower down too. I used origintrail-sally for mine.**
3. It may be possible to not change the node rpc ports at the bottom of this example, I didn't want to risk it so I changed them from 8900 to 8901 and 3000 to 3001.

```
{
        "dh_max_holding_time_in_minutes": 525600,
		"node_port": 5279,
        "network": {
        "hostname": "soda.othub.info",
        "remoteWhitelist": [ "127.0.0.1"]
        },
        "initial_deposit_amount": "4000000000000000000000",
        "blockchain": {
        "implementations": [
                {
                "blockchain_title": "xDai",
                "network_id": "xdai:mainnet",
                "node_wallet": "0x9A79837A9b8Eaf885d07d558d3393EFC14E6fa5A",
                "node_private_key": "377b267d2ab8f5bbf73d06a864d26a97398612a44f37dd50e43e07c2ddd09624",
                "management_wallet": "0x3c79a5653DeF6f8BCbE994Ea1C62e39d657aB25d",
              "dh_price_factor" : "0.1",
              "disable_auto_payouts" : "false"
                }
        ]
        },
    "dataset_pruning": {
      "enabled": true,
      "imported_pruning_delay_in_minutes": 1440,
      "replicated_pruning_delay_in_minutes": 1440
    },
    "database": {
      "provider": "arangodb",
      "username": "root",
      "password": "dqpSG1OsIIzyDJrxq/NF+JWW5sva9muxue5wcU10Mzw=",
      "password_file_name": "arango.txt",
      "port": 8529,
      "database": "origintrail-soda",
      "host": "localhost",
      "max_path_length": 1000,
      "replication_info": {
        "endpoint": "",
        "username": "",
        "password": "",
        "port": "8529"
      }
    },
	"node_rpc_port": 8902,
 "node_remote_control_port": 3002
}
```
4. `nano .env`

Paste this inside:
```NODE_ENV=mainnet```


### Run setup commands for NPM/node

I have never gotten the NPM commands to work such as npm run setup, this just caused it to overwrite files from my first node so I don't recommend it.

Instead use this:
1. `cd /sally`
2. `node scripts/setup.js --configDir /sallyconfig/`
3. `cd /sallyconfig`
4. `ls` and you should see a system.db file in here. If you don't... check your console output and you might find it has overwritten the first nodes system.db file in the /root/.origintrail_noderc/system.db. If it has overwritten it, I recommend restoring the file in here with your backup.

### Running your node/testing it

**Please do not use npm start as it causes it to mix up with your first node. It may be possible to use it in the future but it's not known yet how to fix that.**

1. `cd /sally`
2. `node node_version_check.js && node --max-old-space-size=2048 ot-node.js --configDir /sallyconfig/`

Note the commands behind things like npm start can be found at https://github.com/OriginTrail/ot-node/blob/184d9ea9bcac4540e67a83bd5437660c6965a2b4/package.json which is where I found the node commands.

### Things I have not resolved yet

1. NPM commands don't work (npm run etc) as they're missing the config folder param