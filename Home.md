# TL;DR Masternode Set up Guide

We are going to tun our arc masternode inside of a Linux Container because it is more secure to run it this way. Let&rsquo;s start by updating the server and installing some essential programs:
```bash
yum -y update
yum -y install git docker-compose
git clone https://github.com/kwiksand/arcticoind-docker.git
mkdir -p /crypto/arcticcoin
cd arcticoind-docker/
```

In this file we want to change where the Linux Container looks for it&rsquo;s configuration information to include the pathname /crypto/arcticcoin
```bash
nano docker-compose.yml
```

Now copy the example arc configuration file to where it will permanently reside on this server:
```bash
cp arcticcoin.conf.example /crypto/arcticcoin/arcticcoin.conf
```

We need to create a random password to run the arc service securely:
```bash
date "+%s" | sha256sum | base64 | head -c 64 ; echo
```

copy the long values and add it to the correct fields for username and password inside this file:
```bash
nano /crypto/arcticcoin/arcticcoin.conf
```

Now that the arc configuration is setup we will download and install the arc container:
```bash
docker-compose up -d
```

Now we login to the container and create the masternode:
```bash
docker-compose exec daemon bash
```

Create and view the arc private key
```bash
arcticcoin-cli -conf=/home/arcticcoin/.arcticcoin/arcticcoin.conf goldminenode genkey
```

View arc public key and send exactly 1000 arc to the address made with this command:
```bash
arcticcoin-cli -conf=/home/arcticcoin/.arcticcoin/arcticcoin.conf getaccountaddress mn1
```

The funds will arrive in a minute or so. When they arrive copy the output of this string:
```bash
arcticcoin-cli -conf=/home/arcticcoin/.arcticcoin/arcticcoin.conf goldminenode outputs
```

after you save these values, exit from the container with the following command:
```bash
exit
```
Now we add the values we just created into the wallet for the node. Make a new line based on the values in the Example. Get a copy the server&rsquo;s public internet facing IP address, change the Port number to 7209, copy the private key and goldminenode outputs string into a single line in this file. (note: this is on the host&rsquo;s filesystem, not inside the container)

get the computer IP address
```bash
ip addr
nano /crypto/arcticcoin/goldminenode.conf
```

restart the container
```bash
docker-compose down &amp;&amp; docker-compose up -d
```

log back in:
```bash
docker-compose exec daemon bash
```

check node status:
```bash
arcticcoin-cli -conf=/home/arcticcoin/.arcticcoin/arcticcoin.conf goldminenode list-conf
```
you should start getting payouts in 3-4 days that you can view with the command:

To send the funds to another arc address use the command:


A masternode will require a unique public Internet facing IP to function properly so it is not possible to easily run multiple containers on the same server however if you know what you are doing you could try that out.

Cold Wallet (Separate Master Node and Wallet Node)
	&bull;	DANGER WILL ROBINSON. Although it is entirely possible to run your wallet on the same node as the masternode it is highly not recommended. The software, server, or VPS provider may become compromised and lead to losing your funds. Create a coldwallet on a separate server (preferably on a different platform and or location!) to collect the funds.



Notes:

Debug clues: tail -f /crypto/arcticcoin/debug.log 

If after running the list-conf command NEW_START_REQUIRED and MISSING means something is wrong. ENABLED and PRE_ENABLED means it is working.

Note vultr docker hosts cannot run the masternode and goldmine on the same host due to issues with the software unable to communicate to itself with the externalip.
A possible firewall opening rule: iptables -A INPUT -p udp --dport 7209 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
How to get the private key from a public key:
arcticcoin-cli -conf=/home/arcticcoin/.arcticcoin/arcticcoin.conf dumpprivkey
