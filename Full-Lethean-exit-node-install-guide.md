To follow this guide you need basic knowledge how to use Linux by command line interface. We are using a fresh installed debian 9 64-bit Linux installation. You can rent a VPS online and remotely control it over ssh. If you are a windows user you can use [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). Connect to the ip address of your server. If you connect from a Linux machine you can do it like this:
```bash
ssh root@125.124.123.122
```

## Create user and group
When you first login on a debian server you login as root user. You must create a normal user that is a member of the lthn group. Easiest way to do this is to name the user lthn.

```bash
# useradd -m lthn -s /bin/bash
```
Then you must give the user a password:
```bash
# passwd lthn
```
Store this password in a safe place and don't loose it. Yo will need it to login to your server.

If your user have a different name you can create the group lthn and add this user to the lthn group. Let's say if we created an user named vpnuser (instead of lthn above) then following steps would have been needed. This is only needed if your user have other name than lthn.

```bash
# groupadd lthn
# gpasswd -a vpnuser lthn
```
In the rest of this guide we assume that you have created the user lthn which is a member of lthn group.

**NOTE:** _lthn user is created when installing packages so this step may not be necessary if we install the software packages first. However you should still run the system as a normal user with a password so you might very well do it as the lthn user anyway._

## Update system and install sudo
Before installing anything we want to make sure that the operating system is up-to-date
```bash
# apt-get update
# apt-get upgrade
```
Answer Y to any questions if you want to install upgraded packages. Then we want to install sudo to make it possible for the lthn user to do system administration.
```bash
# apt-get install sudo
```
Now we add the lthn user to the sudo group to allow that this user can use sudo for system administration.
```bash
# gpasswd -a lthn sudo
```
Reboot the server
```bash
# reboot
```
Wait for it to restart and login again but this time with lthn user and password.
It will look something like this:
```bash
login as: lthn
lthn@125.124.123.122's password:
Linux vps694579 4.9.0-9-amd64 #1 SMP Debian 4.9.168-1+deb9u2 (2019-05-13) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Tue Jun  4 15:37:04 2019 from 123.123.123.123
lthn@vps123456:~$

```
Test if you can install system updates with lthn user using sudo. It will ask for your password to execute this and first time you do this you also get a warning message. You can ignore the warning and enter your password for lthn user.
```bash
$ sudo apt-get update
$ sudo apt-get upgrade
```

## Disable remote root login
If sudo worked for the lthn user in previous section you should disable remote root login for security reasons.
```bash
$ sudo nano /etc/ssh/sshd_config
```
Change following line
```bash
PermitRootLogin yes
```
To this line:
```bash
PermitRootLogin no
```
Save the file with Ctrl-O and press Enter.
Exit nano with Ctrl-X

Reboot the server and then check that you can't login with root user but can login with lthn user.
To reboot:
```bash
$ sudo reboot
```
Then login again as described in previous sections of this guide.
If you try to login as root with the root password it should respond with "Access denied".
Login with lthn user and password and use sudo before commands that need root access.

## Change the host name (optional)
When you rent a server you might get a strange hostname like "vps123456" or something similar that the hosting Company set during the installation of the server. You might want to change it:
```bash
$ sudo nano /etc/hostname
```
Change to the hostname you want. Save the file and exit nano.
You should also replace this name and add your own domain (if you have one) in the file /etc/hosts
```bash
$ sudo nano /etc/hosts
```
On this particular server I also had to change "manage_etc_hosts" to false in the file /etc/cloud/cloud.cfg to allow this change (there was a message in the /etc/hosts file that told me to do so, first time I ever seen that).

Reboot and and login again to see if the hostname at command line prompt was changed.
Let's say you changed your host name to usnode then your command line prompt would look like this:
```bash
lthn@usnode:~$
```
This is handy when you are remotely connected to different machines because you see which machine you are logged in to and what user is logged in. It is easy to mix up your terminal windows...


## Get a domain name for your exit node (optional)
Let's say you own the domain extremenet.com and want to access your node by usnode.extremenet.com you add an A-record to your DNS settings for extremenet.com with the name usnode and enter your IP-address for the exit node to that A-record.

An alternative if you have dynamic IP-address as your public internet address (this should also work if you have static IP) is to get a domain name at [DuckDNS](https://www.duckdns.org/) and use an updater script for DuckDNS. An example how to do this is described in [this](https://github.com/T00mm/duckdns) github repository. You will get a domain name like extremenet.duckdns.org or whatever you choose. But you can add this one to your domain as a CNAME record if you want your own domain name for a dynamic IP address as described in the DuckDNS [FAQ](https://www.duckdns.org/faqs.jsp).

With your own domain name you could login from Another Linux machine like this:
```bash
$ ssh lthn@usnode.extremenet.com
```
Or enter usnode.extremenet.com instead of the ip address in the "Host name (or IP address)" in PuTTY and then login as user lthn.

## Add Lethean package repository to Debian package manager.
There is a description how to do this [here](http://monitor.lethean.io/dl/readme.txt).

We are using debian Stretch so we do it like this:
```bash
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install apt-transport-https
$ sudo su
# echo  'deb [trusted=yes] http://monitor.lethean.io/dl/stretch/ ./' >/etc/apt/sources.list.d/lethean.list
# exit
$ sudo apt-get update
```
## Install software packages
```bash
$ sudo apt-get install lethean-vpn
```


For the exit node we also need the lethean-wallet-vpn-rpc and lethean-wallet-cli packages. Install them:
```bash
sudo apt-get install lethean-wallet-cli lethean-wallet-vpn-rpc 
```

## Run the deploy script
After installing the software packages we need to run the deploy script when we install the exit node for the first time. This should only be done when installing from scratch. There are other ways to do upgrades and change of configuration.

When installing lethean-vpn package we got a script file /usr/bin/lthn-easy-deploy-node.sh installed. This script have some environment variables we should set and the easiest way to change them is to edit the script itself. But we don't want the change the original script because it might be overwritten at upgrades of packages and it is also nice to have the original version left in case we do something stupid while editing. So let's create our own copy:
```bash
$ sudo cp /usr/bin/lthn-easy-deploy-node.sh /usr/bin/custom-lthn-easy-deploy-node.sh
```
And now we can edit our copy using the nano editor
```bash
$ sudo nano /usr/bin/custom-lthn-easy-deploy-node.sh
```
Let's say we want our node to be named SuperEasyNode, have our own wallet password "sdriuwe589ns9e8" and wallet name "supereasynode". We want to use sync.lethean.io as daemon host (as default) and change the CA password to "syriymnw49". Let's also set certificate name CACN to "SuperEasyNode". We want to change te Proxy port to 8081 because many port scanners is abusing port 8080 so we want to use some other port. We must change the endpoint to use our exit node address or domain name. As discussed earlier we can say we have the name usnode.extremenet.com. The PROVTYPE is set to "residental" if you have the exit node at home. If you rent a server from a server host it is not residental so we set it to commercial because we rent a VPS in this case. So with all this info we edit the contents in the variables as follows (leave the rest of the file untouched):
```bash
# Set defaults. Can be overriden by env variables
[ -z "$LTHNPREFIX" ] && LTHNPREFIX=/
[ -z "$PROVIDERID" ] && PROVIDERID=""
[ -z "$PROVIDERKEY" ] && PROVIDERKEY=""
[ -z "$DAEMON_HOST" ] && DAEMON_HOST="sync.lethean.io"
[ -z "$WALLETFILE" ] && WALLETFILE="/var/lib/lthn/supereasynode"
[ -z "$WALLETPASS" ] && WALLETPASS="sdriuwe589ns9e8"
[ -z "$CAPASS" ] && CAPASS=syriymnw49
[ -z "$CACN" ] && CACN=SuperEasyNode
[ -z "$ENDPOINT" ] && ENDPOINT="usnode.extremenet.com"
[ -z "$PORT" ] && PORT="8081"
[ -z "$PROVTYPE" ] && PROVTYPE="commercial"

```
Please don't just copy these settings. Choose your own settings you want to use on your own exit node!
Save the script file in nano with Crtrl-O and then exit nano with Crtrl-X

It is good to save the output when the script run because it show important information how to restore the wallet, error messages and other things. I have not found this is logged by default so we are doing this manually by redirecting the standard output and error out to a text file deploy.log like this:

```bash
$ sudo custom-lthn-easy-deploy-node.sh &> deploy.log
```
The command may take a while because it generates certificates that need some time of calculation. Just be patient until the command is completed. It may need several minutes.

When completed check the file with:
```bash
$ cat deploy.log
```
**NOTE:** _Here we got following error, after installing on clean debian 9:_
_"dispatcher.ini already exists! Stopping. To continue, remove old /etc/lthn/dispatcher.ini and run again by yourself!"_
Github issue [#111](https://github.com/LetheanMovement/lethean-vpn/issues/111)

To fix this error we delete the file  /etc/lthn/dispatcher.ini
```bash
$ sudo rm /etc/lthn/dispatcher.ini
```
Delete deploy.log file and run the deploy script again:
```bash
$ rm deploy.log
$ sudo custom-lthn-easy-deploy-node.sh &> deploy.log
```

When completed check the file with:
```bash
$ cat deploy.log
```
The file contains all information needed to get access to the coins in the wallet (the 25 Words for recovery). Please write the 25 Words down at a safe place before deleting this file. Or store the file at a safe place. Also make backup of the generatted wallet.key file (here supereasynode.key) and your wallet password. You also would like to keep the your wallet address. 

**NOTE:** _Got "unable to write 'random state'" messages in the deploy.log file_

**NOTE2:** _haproxy.service is still running after executing lthn-easy-deploy-node as root. The part of the script that stop and disable haproxy.service and openvpn.service does not seem to work. Tinyproxy.service is running though._

Github issue [#112](https://github.com/LetheanMovement/lethean-vpn/issues/112)

Temporary fix: Stop and disable haproxy.service and openvpn.service manually
```bash
$ sudo systemctl stop haproxy.service
$ sudo systemctl disable haproxy.service
$ sudo systemctl stop openvpn.service
$ sudo systemctl disable openvpn.service
```

## Syncronize the wallet with blockchain and test that it works
The wallet files are stored in the directory /var/lib/lthn
We can take a look:
```bash
$ ls /var/lib/lthn/
ha  log  ovpn  run  supereasynode  supereasynode.address.txt  supereasynode.keys
```

To confirm that the wallet is OK we can try it with the command line wallet lethean-wallet-cli using sync.lethean.io as daemon host. Use the wallet password entered in WALLETPASS variable in the custom-lthn-easy-deploy-node.sh file above.
```bash
$ lethean-wallet-cli --daemon-host sync.lethean.io --wallet-file /var/lib/lthn/supereasynode
Lethean 'Congo' (v3.1.0-89c3f11)
Logging to lethean-wallet-cli.log
Wallet password: ***************
Opened wallet: iz4GWcmt8BVbct3GhaEBNAJBknfb2yL1iQkCcfDgnEm2g3q7UrwukXoMteJGhUyFAyME6QNMFJddQ1jUdJBEQR6U2jQi1Z2zn
**********************************************************************
Use "help" command to see the list of available commands.
**********************************************************************
Starting refresh...
Height 210625 / 452801
```
The refresh might take a while. It is the wallet syncing with the blockchain. Let it complete. You really want to be able to use this wallet because it is here you receive the payments to your exit node. If you want you can copy the wallet files (use the scp command or WinSCP if you are on Windows) and use them in your GUI wallet at home to access your funds on the exit node. However it is still good to know how to use the command line wallet. Once the refresh is completed you can learn more by entering help command in the wallet. Stop the wallet by Writing exit and press enter.

## Setup of lethean-wallet-vpn-rpc
The exit node use automatic control of incoming transactions of LTHN cryptocurrency to the wallet before it accept incoming VPN connections. To programmatically control the wallet we need a wallet version specialized for remote programmatically usage. The lethean-wallet-vpn-rpc service enables an API (Applicaion Programming Interface) that can be used by other software to control the wallet functions programatically. RPC stands for Remote Programming Client.

There is a lethean-wallet-vpn-rpc.service unit file for systemd. This service use settings that are stored in the file /etc/default/lethean-wallet-vpn-rpc. However by some reason the settings entered in the deploy script have not been copied to the default settings file. 

**NOTE:** _Created github issue [#110](https://github.com/LetheanMovement/lethean-vpn/issues/110) for this to make the setup easier._

So we do it manually:

```bash
$ sudo nano /etc/default/lethean-wallet-vpn-rpc
```

It looks like this when opened:
```bash
LETHEANWALLET=/var/lib/lthn/wallet
RPCPORT=13660

# To redirect to global daemon
#DAEMONHOST=sync.lethean.io
DAEMONHOST=localhost

RPCLOGIN="user:pass"

WALLETPASS="walletpass"
```
If you changed WALLETFILE in the deploy script you need to change LETHEANWALLET here. Since we are not using a local daemon we need to change DAEMONHOST. WALLETPASS should be set to same as the password for the wallet. Here is an example how we may do it:
```bash
LETHEANWALLET=/var/lib/lthn/supereasynode
RPCPORT=13660

# To redirect to global daemon
DAEMONHOST=sync.lethean.io
#DAEMONHOST=localhost

RPCLOGIN="user:pass"

WALLETPASS="sdriuwe589ns9e8"
```
If you change RPCLOGIN you need to also change dispatcher.ini to use that as wallet-username and wallet-password variables to the same.

Now is a good time to test if the lethean-wallet-vpn-rpc service can be started without any error. If you use local daemon you should have lethean-daemon running first and wait until blockchain is fully synced. But here we use the remote node so we don't have to wait for the letheand to sync.

```bash
$ sudo systemctl start lethean-wallet-vpn-rpc.service
$ systemctl status lethean-wallet-vpn-rpc.service
```
If it works it should say something like "Active: active (running)" and show no failed status.
Now we can enable the service to start at boot:
```bash
$ sudo systemctl enable lethean-wallet-vpn-rpc.service
```

There is a log file /var/log/lthn/wallet-vpn-rpc.log that we can check too:
```bash
$ cat /var/log/lthn/wallet-vpn-rpc.log
```
It should not show any errors at bottom of the file (there may be old errors from previous runs still left in the file).

## Setup tinyproxy
First stop tinyproxy.service in case it is running.
```bash
$ sudo systemctl stop tinyproxy.service
```

Now we can take a look at the content of the tinyproxy configuration file:
```bash
$ cat /etc/tinyproxy/tinyproxy.conf
```
Following settings are good, it makes it only possible to connect to tinyproxy locally:
```bash
#
# Allow: Customization of authorization controls. If there are any
# access control keywords then the default action is to DENY. Otherwise,
# the default action is ALLOW.
#
# The order of the controls are important. All incoming connections are
# tested against the controls based on order.
#
Allow 127.0.0.1
#Allow 192.168.0.0/16
#Allow 172.16.0.0/12
#Allow 10.0.0.0/8
```
It should only allow 127.0.0.1.

These lines are also interesting:
```bash
#
# ConnectPort: This is a list of ports allowed by tinyproxy when the
# CONNECT method is used.  To disable the CONNECT method altogether, set
# the value to 0.  If no ConnectPort line is found, all ports are
# allowed (which is not very secure.)
#
# The following two ports are used by SSL.
#
ConnectPort 443
ConnectPort 563
```
There is no reason to connect to port 563. This port is used for NNTP over TLS/SSL and we don't want to allow that.
We should also allow port 80 for http and port 8443 to make Tradeogre work properly. Speedtest.net use ports 8080 and 5060 to measure speed but port 8080 might be good to not open because it can be abused by proxy scanners. You decide but I choose following settings in that section:
```bash
ConnectPort 80
ConnectPort 443
ConnectPort 5060
ConnectPort 8443
```
Edit the file as usual with nano
```bash
$ sudo nano /etc/tinyproxy/tinyproxy.conf
```
Change the ConnectPort settings as you wish.

Now when we feel safe with tinyproxy settings we can enable and start tinyproxy.service
```bash
$ sudo systemctl enable tinyproxy
$ sudo systemctl start tinyproxy
```
Check status:
```bash
$ systemctl status tinyproxy
```

Tinyproxy can be tested with curl. First we need to install curl:
```bash
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install curl
```
By using the -x option in curl we can specify a proxy address to use to load the wbpage we specify with the -L option. Example:
```bash
$ curl -x http://127.0.0.1:8888 -L https://www.youtube.com
```
This should load html code that should fill your screen with text. If that works the proxy can be used by lethean-vpn, as specified in dispatcher.ini file. You may need to edit a line in dispatcher.ini to avoid issues with tinyproxy. Probably ipv6 issues that may cause problems if you don't change it: 

backend_proxy_server=127.0.0.1:8888

See github issue [#113](https://github.com/LetheanMovement/lethean-vpn/issues/113)

## Configure the sdp.json file

SDP is an abbreviation for Service Description Protocol and the sdp.json file cointains data of the services that are provided by the exit node. We need to customize the content of this file to describe the exit node and the services.

The contents of the sdp.json file generated by the deploy script looks something similar to this:
```bash
{
   "protocolVersion": 1,
   "provider": {
      "certificates": [
         {
            "cn": "ignored",
            "content": "-----BEGIN CERTIFICATE-----MIIFGDCCAwCgAwIBAgIJAMt6wFAS9JyQMA0GCSqGSIb3DQEBCwUAMBkxFzAVBgNVBAMMDkxUSE5FYXN5RGVwbG95MB4XDTE5MDYwNTE0NDkyN1oXDTM5MDUzMTE0NDkyN1owGTEXMBUGA1UEAwwOTFRITkVhc3lEZXBsb3kwggIiMA0GCSqGSIb3DQEBAQUAA4ICDwAwggIKAoICAQDSfb9fVnTJOaCuP9fp/s9rPeLguIzgsjkWNIpd5Mqalxy/oDz/ymk74C2O8f3lekrO9HXu/tgmawQPXs02IFtHTOV69iAsytHuLHgFwOpT3QYEKbkHgWlWbjBjLlvtfCHYt7MhnPcJ2hTDUH1PMKFwa+9PiXNFNU+LbZMHPMQ7cAmh5Bu4L6YdzfE0EwNLc7AJuG/5xeV2kokzMkSUyr6SWm3A/wgbo0mxHHAWJDNMJy0OWKqQArlfiGziCrGw0v1IATM5MDUzMTE0NDkyN1owGTEXMBUGA1UEAwwOTFRITkVhc3lEZXBsb3kwggIiMA0GCSqGSIb3DQEBAQUAA4ICDwAwggIKAoICAQDSfb9fVnTJOaCuP9fp/s9rPeLguIzgsjkWNIpd5Mqalxy/oDz/ymk74C2O8f3lekrO9HXu/tgmawQPXs02IFtHTOV69iAsytHuLHgFwOpT3QYEKbkHgWlWbjBjLlvtfCHYt7MhnPcJ2hTDUH1PMKFwa+9PiXNFNU+LbZMHPMQ7cAmh5Bu4L6YdzfE0EwNLc7AJuG/5xeV2kokzMkSUyr6SWm3A/wgbo0mxHHAWJDNMJy0OWKqQArlfiGziCrSQb8aFzuULSuqXtT2JgZ/6t2leyGJiOn4iL2ZjyyySnqOQ/ktTo60NBa6tZ6yj0ojOQ1iJHocgsUZbHpcxlg+4PZAIf1BnX7TfUQ2l7arcfHP4hGoch74/+Ld00+AtnDeensR5psVmsq2WVe0J+UT5RlhprbilNIMc01vID1IOIU6DVlc55f6t+46OzLgfd9Zx52P3Xk7IO5SOKsHvtrAkauh0c8IuHuZoqTLoKAlVg2DKaQBGBQYWrIqfpZS1c1yqt1kVe/4nAWVhaiTK6FNST4TXop24edPaHoKbBXPkE7SPw7fys1Y3zEyQlf5SymQ8vi/hrVOn+GzUoUBlUdHvksWRK3BQ+dLqAU6q5AT+RVQ91zDRxoi+NkIBFut7JtHd8gNAoaWt7WxqnK3JnNHDBerE5U4jvN9fJChgFoTwRmuAVkHVx/HbI-----END CERTIFICATE-----",
            "id": 0
         }
      ],
      "id": "2e257307d9e17b5a04aa00ed45019efefb24c9c0fe1f07d9e17b5a04aacf4a76e",
      "name": "EasyProvider",
      "nodeType": "commercial",
      "terms": "{providerterms}",
      "wallet": "iz4GWcmt8BVbct3GhaEBNAJBknfb2yL1iQkCcfDgnEm2g3q7UrwukXoMteJGhUyFAyME6QNMFJddQ1jUdJBEQR6U2jQi1Z2zn"
   },
   "services": [
      {
         "allowRefunds": false,
         "certificates": [
            {
               "id": 0
            }
         ],
         "cost": "0.00100000",
         "disable": false,
         "downloadSpeed": 1000000,
         "firstPrePaidMinutes": 10,
         "firstVerificationsNeeded": 0,
         "id": "1A",
         "name": "proxy",
         "proxy": [
            {
               "endpoint": "usnode.extremenet.com",
               "port": "8081/TCP"
            }
         ],
         "subsequentPrePaidMinutes": 30,
         "subsequentVerificationsNeeded": 1,
         "type": "proxy",
         "uploadSpeed": 1000000,
         "vpn": []
      }
   ]
}
```
Take a look at sourcecode for [sdp.py](https://github.com/LetheanMovement/lethean-vpn/blob/master/lib/sdp.py) to get all the details about the fields.

"protocolVersion": Don't change this
### Provider description
"provider": Information regarding your provider. See description of fields below.

"certificates": Don't change. These are generated by the deploy script.

"id": This is the Provider ID. Should be the same as the content of the file /etc/lthn/provider.public and is set by the deploy script so you should not need to change it.

"name": 
`'Enter provider name. This will be displayed to users. Use up to 16 alphanumeric characters, symbols allowed: '`
You should change this, otherwise the node will be called "EasyProvider" in exit node list in the wallet and on nodes.lethean.io. In our example we call it "SuperEasyNode".

"nodeType": 
`validNodeTypes = ['residential', 'commercial', 'government']`
Set the same as in dispatcher.ini. This is currently only for information and does not affect the function of your node. Default is residential which means it is located at home. If you rent a server I think commercial is more accurate. Or perhaps it means if you run it as company or privately? I am not sure but it does not matter much for now. If you are a government I guess you set it to government :-)

"terms": 
`'Enter provider terms. These will be displayed to users. Up to 50000 characters. '`
Should be set same as in dispatcher.ini. It is the terms of usage of your exit node. Maybe could e a link to a description on your website or a short text. I don't think it is used anywhere yet.

"wallet": This is the wallet address to where users of your exit node pay for usage. This is also set by the deploy script and should only be changed if you manually replace the wallet afterwards. In our example it is the same address as the contents of the /var/lib/lthn/supereasynode.address.txt file. If you never changed wallet file in the deploy script variables it would be /var/lib/lthn/wallet.address.txt

### Services description

"services": This field describes the services on the exit node. Can be one or more proxy and VPN services. Default is one proxy service. You need to edit some fields to match your exit node. See below.

"allowRefunds": This is not implemented yet so don't change it. Keep it set to false.

"certificates": I never change this but I think it is possible to generate different certificates and choose which one to use here. Just keep it and don't change this field unless you really know what you are doing :-)

"cost": The price of the service in LTHN per minute. Change this to the price you wan't your customers to pay for this service.

"disable": This field is set to false before uploading the sdp.json file to have the service visible in GUI wallet and on nodes.lethean.io. To remove your service you set this field to true and upload sdp.json again. Keep this in mind in case you want to reinstall your exit node, generating new certificates or quit your node from being published. You need to disable it and upload before removing the installation on your exit node. If not there will be a non-working exit node published in the wallet which is bad. In time it will be removed if you don't pay subscription but keep it clean please! Also if doing maintenance it is good to first disable the exit node before stopping the services. After maintenance you enable it again when everything is working.

"downloadSpeed": This is information to your users what the download speed in bits/second is. This setting does not affect the speed of your exit node, it is information only. So test your node and adjust to the real speed your users normally can get. To set 10 Mbit/s set it to 10000000

"firstPrePaidMinutes": 
`'How many minutes of access are required to be prepaid for the first payment from a client? Minimum 10, maximum 1440 minutes.'`
This is the first payment period. I reccomend at least 30 minutes to make your node work properly. The price of the first payment will be this value multiplicated with the price setting. Keep in mind that each payment have a transfer fee (currently around 0.1 LTHN) so in order to make the exit node get most of the payments you should make sure that each payment is not too low. I recommend at least 1 LTHN per payment. So if price is set to 0.001 LTHN / min the payment period should be at least 1000 minutes. Otherwise a big part of customers payments would be lost as fees to miners. The fees could change in future, especially if "bulletproofs" is implemented from Monero.

"firstVerificationsNeeded": This is how many blockchain verifications is needed to accept the payment for the first payment. This value must be set to 0 to make the exit node connect fast enough. Don't change this to anything else than 0!

"id": 
`# we use two hex digits to represent the service ID (range = 16 [0x10] to 255 since two digits must be used)`
This is the identification of this particular service. It must be in range 10 - FF in hex. You can leave this as "1A" for your first service. Only need to change this when having multiple services on one exit node.

"name": 
`'Specify name of service [32 characters, numbers and spaces allowed] '`
`[a-zA-Z0-9 ,.-_]`
This is a description of the service. There is a limitation of the length (32 characters max) and what characters that are allowed. You will get error message when uploading sdp.json if not set properly. Use it to let your users know what this service do. Many just leave it as Proxy or VPN but maybe you have some special thing you want to describe like "superfast proxy", "adblock" or whatever. The text is visible in GUI wallet and on nodes.lethean.io below the provider name.

"proxy": This field have subfields "endpoint": describing what address/IP and "port" which incoming port to connect to. You must change it to match your exit node and if set in deploy script it is already prefilled but check that it is correct. Also you need to make sure that your firewall allows this connection.

"subsequentPrePaidMinutes": This is payment periods after the first one. Set it in minutes and at least 30.

"subsequentVerificationsNeeded": Set it to how many verifications are needed in blockchain to accept payment. This is up to you to decide. Default value 1 works without problems.

"type": "proxy" for a proxy service and "vpn" for VPN.

"uploadSpeed": The upload speed in bits/second. See description of downloadspeed above. Only information to customers and you should set it to show the real speed of the connection the users can get.

"vpn": Contents of field should not be changed. []
If you have a vpn service this field is "proxy" instead of "vpn".
Don't know what it is used for but is specified by the protocol.

### Edit sdp.json file

```bash
sudo nano /etc/lthn/sdp.json
```
After editing the file should look similar to this
```bash
{
   "protocolVersion": 1,
   "provider": {
      "certificates": [
         {
            "cn": "ignored",
            "content": "-----BEGIN CERTIFICATE-----MIIFGDCCAwCgAwIBAgIJAMt6wFAS9JyQMA0GCSqGSIb3DQEBCwUAMBkxFzAVBgNVBAMMDkxUSE5FYXN5RGVwbG95MB4XDTE5MDYwNTE0NDkyN1oXDTM5MDUzMTE0NDkyN1owGTEXMBUGA1UEAwwOTFRITkVhc3lEZXBsb3kwggIiMA0GCSqGSIb3DQEBAQUAA4ICDwAwggIKAoICAQDSfb9fVnTJOaCuP9fp/s9rPeLguIzgsjkWNIpd5Mqalxy/oDz/ymk74C2O8f3lekrO9HXu/tgmawQPXs02IFtHTOV69iAsytHuLHgFwOpT3QYEKbkHgWlWbjBjLlvtfCHYt7MhnPcJ2hTDUH1PMKFwa+9PiXNFNU+LbZMHPMQ7cAmh5Bu4L6YdzfE0EwNLc7AJuG/5xeV2kokzMkSUyr6SWm3A/wgbo0mxHHAWJDNMJy0OWKqQArlfiGziCrGw0v1IATM5MDUzMTE0NDkyN1owGTEXMBUGA1UEAwwOTFRITkVhc3lEZXBsb3kwggIiMA0GCSqGSIb3DQEBAQUAA4ICDwAwggIKAoICAQDSfb9fVnTJOaCuP9fp/s9rPeLguIzgsjkWNIpd5Mqalxy/oDz/ymk74C2O8f3lekrO9HXu/tgmawQPXs02IFtHTOV69iAsytHuLHgFwOpT3QYEKbkHgWlWbjBjLlvtfCHYt7MhnPcJ2hTDUH1PMKFwa+9PiXNFNU+LbZMHPMQ7cAmh5Bu4L6YdzfE0EwNLc7AJuG/5xeV2kokzMkSUyr6SWm3A/wgbo0mxHHAWJDNMJy0OWKqQArlfiGziCrSQb8aFzuULSuqXtT2JgZ/6t2leyGJiOn4iL2ZjyyySnqOQ/ktTo60NBa6tZ6yj0ojOQ1iJHocgsUZbHpcxlg+4PZAIf1BnX7TfUQ2l7arcfHP4hGoch74/+Ld00+AtnDeensR5psVmsq2WVe0J+UT5RlhprbilNIMc01vID1IOIU6DVlc55f6t+46OzLgfd9Zx52P3Xk7IO5SOKsHvtrAkauh0c8IuHuZoqTLoKAlVg2DKaQBGBQYWrIqfpZS1c1yqt1kVe/4nAWVhaiTK6FNST4TXop24edPaHoKbBXPkE7SPw7fys1Y3zEyQlf5SymQ8vi/hrVOn+GzUoUBlUdHvksWRK3BQ+dLqAU6q5AT+RVQ91zDRxoi+NkIBFut7JtHd8gNAoaWt7WxqnK3JnNHDBerE5U4jvN9fJChgFoTwRmuAVkHVx/HbI-----END CERTIFICATE-----",
            "id": 0
         }
      ],
      "id": "2e257307d9e17b5a04aa00ed45019efefb24c9c0fe1f07d9e17b5a04aacf4a76e",
      "name": "SuperEasyNode",
      "nodeType": "commercial",
      "terms": "See https://extremenet.com",
      "wallet": "iz4GWcmt8BVbct3GhaEBNAJBknfb2yL1iQkCcfDgnEm2g3q7UrwukXoMteJGhUyFAyME6QNMFJddQ1jUdJBEQR6U2jQi1Z2zn"
   },
   "services": [
      {
         "allowRefunds": false,
         "certificates": [
            {
               "id": 0
            }
         ],
         "cost": "0.10000000",
         "disable": false,
         "downloadSpeed": 10000000,
         "firstPrePaidMinutes": 30,
         "firstVerificationsNeeded": 0,
         "id": "1A",
         "name": "My very special proxy service",
         "proxy": [
            {
               "endpoint": "usnode.extremenet.com",
               "port": "8081/TCP"
            }
         ],
         "subsequentPrePaidMinutes": 30,
         "subsequentVerificationsNeeded": 1,
         "type": "proxy",
         "uploadSpeed": 10000000,
         "vpn": []
      }
   ]
}
```
### Edit dispatcher.ini file
Now it is time to take another look at the file /etc/lthn/dispatcher.ini
This file together with sdp.json contains configuration that is used by the lthnvpnd (VPN dispatcher) service. 

```bash
sudo nano /etc/lthn/dispatcher.ini
```
Set provider-name same as in sdp.json. In our example SuperEasyNode
Set provider-terms same as in sdp.json (not sure if it is used for anything here, probably mostly for your own reference).

The name variable for each service (in the [service-1A] section] should be set the same as in sdp.json. I beleive it is mostly used to see in logs "started service blablabla" and it is good to know which service we are setting up. Don't think it change any funcionality.

If you have a line "endpoint=127.0.0.1" you can remove it, it is not needed here.

We have only configured service 1A in sdp.json so we can remove the [service-1B] section. It is set to enabled=false so it does not do anything but I prefer to keep the file clean. Do as you wish. The enabled=false line is useful if you want to temporary disable a service. Then you can set enabled=false in dispatcher.ini for the service and disabled: "true" in sdp.json for the same service. 

After editing the dispatcher.ini file should look similar to this:
```bash
[global]
;log-level=DEBUG
ca=/etc/lthn/ca/certs/ca.cert.pem
provider-id=2e2573577e9b6c924b500ed45019efefb24c9c0fe1f07d9e17b5a04aacf4a76e
provider-key=690c1a59ca4b2d4b1da2008278f76070decd1b4e59df6544cf565984e892e824
provider-name=SuperEasyNode
provider-terms=See https://www.extremenet.com

wallet-address=iz4GWcmt8BVbct3GhaEBNAJBknfb2yL1iQkCcfDgnEm2g3q7UrwukXoMteJGhUyFAyME6QNMFJddQ1jUdJBEQR6U2jQi1Z2zn
wallet-username=user
wallet-password=pass

[service-1A]
name=My very special proxy service
backend_proxy_server=127.0.0.1:8888
crt=/etc/lthn/ca/certs/ha.cert.pem
key=/etc/lthn/ca/private/ha.key.pem
crtkey=/etc/lthn/ca/certs/ha.both.pem
```

**NOTE:** _The backend_proxy_server was originally set to localhost:8888 but I have experienced problems with tinyproxy when using localhost instead of 127.0.0.1. Instead of tinyproxy it is also possible to use squid proxy and then the default port is 3128 instead of 8888._

### Setup lethean-vpn-server.service (lthnvpnd daemon)
Start the lethean-vpn-server.service with following command:
```bash
$ sudo systemctl start lethean-vpn-server.service
```
Then check the status of the service:
```bash
$ systemctl status lethean-vpn-server.service
```
We can also examine the log in realtime using this command to debug any failure:
```bash
$ sudo journalctl -u lethean-vpn-server.service -fe
```
To stop viewing log press Ctrl-C

**NOTE:** _There was some problems at the time of writing this guide. See issue [#102](https://github.com/LetheanMovement/lethean-vpn/issues/102). Did the workaround described in the issue and could continue._

This time it started correctly so no debugging was needed.
Now we enable the service to make it autostart at boot.
```bash
$ sudo systemctl enable lethean-vpn-server.service
Created symlink /etc/systemd/system/multi-user.target.wants/lethean-vpn-server.service → /lib/systemd/system/lethean-vpn-server.service.
```

We should check that it starts correctly after reboot but now we continue with exit node setup.

**NOTE:** _I got another issue with startup order of services. Had to do some adjustments to make it work. See github issue [#109](https://github.com/LetheanMovement/lethean-vpn/issues/109)_

### Publish the exit node on the marketplace
To make the exit node visible for customers in Lethean GUI wallet, in lthnvpnc client and on nodes.lethean.io we must upload the service description file sdp.json to Lethean SDP server. This is done by using the lvmgmt program like this:
```bash
$ lvmgmt -U
```
You will get a message similar to this:
```bash
WARNING:lvmgmt:Uploading SDP to server {'sdp': 'https://sdp.lethean.io/v1'}
INFO:audit:type=SDP,obj=//etc/lthn/sdp.json,action=UPLOAD,
INFO:audit:type=SDP_WALLET,paymentid=2E2573577E9B6C924B500ED45019EFEFB24C9C0FE1F07D9E17B5A04AACF4A76E,wallet=iz4xKrEdzsF5dP7rWaxEUT4sdaDVFbXTnD3Y9vXK5EniBFujLVp6fiAMMLEpoRno3VUccxJPnHWyRctmsPiX5Xcd3B61aDeas,action=NEED_PAYMENT,
ERROR:lvmgmt:Failed to upload service/provider config to SDP server!
ERROR:lvmgmt:You must send payment to the SDP before your service(s) will be uploaded! See documentation.
ERROR:lvmgmt:Error uploading SDP!
```
To use the exit node marketplace you must pay a monthly service fee of 10 LTHN. The message above is both a description where and how to pay and an error that payment is needed. You should pay to LTHN address iz4xKrEdzsF5dP7rWaxEUT4sdaDVFbXTnD3Y9vXK5EniBFujLVp6fiAMMLEpoRno3VUccxJPnHWyRctmsPiX5Xcd3B61aDeas with a payment id that is the same as the provider-id of your exit node. The error message above give you the payment-id you should use and also the payment address. Easiest way to pay is to use your GUI wallet and send 10 LTHN to the address above and with the payment-id you get when you run the command (not the same as shown above). Remember that you must repeat this payment every month to keep your exit node alive on the marketplace.

After you paid you have to wait a few minutes to get confirmation in the blockchain. The SDP server wallet will check if there is a payment with the same payment-id as the provider-id in the sdp.json file you are trying to upload. 

When payment is completed and properly confirmed in blockchain we try to publish the exit node again:
```bash
$ lvmgmt -U
WARNING:lvmgmt:Uploading SDP to server {'sdp': 'https://sdp.lethean.io/v1'}
INFO:audit:type=SDP,obj=//etc/lthn/sdp.json,action=UPLOAD,
INFO:audit:wallet=iz4xKrEdzsF5dP7rWaxEUT4sdaDVFbXTnD3Y9vXK5EniBFujLVp6fiAMMLEpoRno3VUccxJPnHWyRctmsPiX5Xcd3B61aDeas,type=SDP_WALLET,paymentid=2E2573577E9B6C924B500ED45019EFEFB24C9C0FE1F07D9E17B5A04AACF4A76E,action=NEED_PAYMENT,
WARNING:lvmgmt:SDP upload succeeded!
```
This time it was successful! Now the exit node should be alive and visible on Lethean marketplace. It will show up in GUI wallet almost instantly but nodes.lethean.io is not updated as often so you may need to wait a while until you can see it there. We can use the Lethean VPN client to check if we can see our exit node. We can serach for the provider name using grep utility to find the line.

```bash
$ lthnvpnc list | grep SuperEasyNode
local:2e2573577e9b6c924b500ed45019efefb24c9c0fe1f07d9e17b5a04aacf4a76e/1A(pl01.lethernet.com:8081/TCP),proxy,SuperEasyNode,My very special proxy service
```
NOTE: It show up as local instead of sdp if you do this command on the exit node. a better way to be sure it is published is to run it on another machine. Or just take a look in the GUI wallet and see if it is there.

If it did not show up you can try view all exit nodes and see if you can spot it.
```bash
$ lthnvpnc list
```
Maybe you frogot set the name in sdp.json and it show up as EasyProvider :-)

Now you can test the Proxy bu connecting from GUI wallet. Start browser (Chrome or Firefox) and enable Lethean plugin and try web surfing. Check your location with some ip checking service as https://checkmyip.com/. Test your speed with speedtest.net. Hopefully everything should work!

### Reboot and see if it still works
```bash
$ sudo reboot
```
Wait until it is rebooted and test the exit node again.
Log in to exit node and check status of services.
```bash
$ systemctl status
```
Everything should work and there should be no errors.

### Using loacal Lethean daemon (optional)
Start Lethean daemon
```bash
$ sudo systemctl start lethean-daemon.service
```
You might have to wait several hours for it to download blockchain and syncing to blockchain. I have not been able to fully test this yet using debian pacages because I have not large enough disk drive on my VPS server. You would need more than the 20 GB I have.

#### Change from remote daemon to local daemon
Edit /etc/default/lethean-wallet-vpn-rpc file:
```bash
$ sudo nano /etc/default/lethean-wallet-vpn-rpc
```
Change the DAEMONHOST to localhost, similar to this:
```bash
LETHEANWALLET=/var/lib/lthn/supereasynode
RPCPORT=13660

# To redirect to global daemon
#DAEMONHOST=sync.lethean.io
DAEMONHOST=localhost

RPCLOGIN="user:pass"

WALLETPASS="sdriuwe589ns9e8"
```
Restart the lethean-wallet-vpn-rpc.service and lethean-vpn-server.service.
```bash
$ sudo systemctl restart lethean-wallet-vpn-rpc.service
$ sudo systemctl restart lethean-vpn-server.service
```

### Setting up firewall with iptables
Firewall setup is described separately [here](https://github.com/ronnylov/lethean-vpn/blob/feature/ronnylov/iptables/server/firewall/FIREWALL.md).

We are going to make a custom firewall setup for the SuperEasyNode example (the exit node we set up in this guide). We are going to add one OpenVPN service using port 20001 UDP so we can as well prepare the firewall for this too. We are going to have a simple DNS setup where the clients can use any public DNS server on internet or (if we setup one) a DNS server on the exit node itself. We are going to use a restricted exit policy (see the firewall doc linked above). We are also allowing ssh connections to the server but doing some limiting to block some abusers.

First to make the OpenVPN server work we must enable forwarding in Linux. Edit /etc/sysctl.conf
```bash
$ sudo nano /etc/sysctl.conf
```
A bit down in the document you should see following lines:
```bash
# Uncomment the next line to enable packet forwarding for IPv4
#net.ipv4.ip_forward=1
```
Lines starting with # is comments. So to uncomment we remove the # character like this:
```bash
# Uncomment the next line to enable packet forwarding for IPv4
net.ipv4.ip_forward=1
```
Then save with Ctrl-O and exit nano editor with Ctrl-X
This change will enable packet forwarding after next reboot. We don't need to enable it at runtime now, we can just reboot when we have completed firewall setup.

Now we are going to download the iptables script example "iptables_lethernet.sh". You may need to install wget first if not already installed. Download the script example like this:
```bash
$ wget https://raw.githubusercontent.com/ronnylov/lethean-vpn/feature/ronnylov/iptables/server/firewall/examples/iptables_lethernet.sh
```
We can rename it to iptables.sh
```bash
$ mv iptables_lethernet.sh iptables.sh
```
We need to figure out what is the name of the external network interface that connects to internet
```bash
$ ip address | grep inet
    inet 127.0.0.1/8 scope host lo
    inet6 ::1/128 scope host
    inet 147.135.208.118/32 brd 147.135.208.118 scope global ens3
    inet6 fe80::f816:3eff:fe7e:436c/64 scope link
$ ip route
default via 147.135.208.1 dev ens3
147.135.208.1 dev ens3 scope link
```
In this case we only had one network interface other than lo (lo is for localhost, loopback interface). Your server may have many interfaces but look after the one with your external ip address. The ip route command show default route which usually goes to external internet interface too. So the conclusion is that in this case we connect to internet through the network interface named ens3.

We need to set this in iptables.sh
EXTIF=ens3
We also set other variables as discussed in the firewall readme and in script comments to match our setup.

Edit the file:
```bash
$ nano iptables.sh
```

Knowing name of external interface is ens3 and the other stuff mentioned in beginning of this chapter we should set the variables like this:
```bash
EXTIF=ens3         # The name of the network interface which is connected to internet

POLICY=reduced     # See description of polices below
TORRENTS=no        # Setting TORRENTS=no does not mean all torrents are blocked, just that common torrents port are blocked.

PROXYPORT1=8081    # This is the endport port set in sdp.json for the first proxy service
PROXYPORT2=        # This is the endport port set in sdp.json for the second proxy service
PROXYPORT3=        # This is the endport port set in sdp.json for the third proxy service

VPNPORT_UDP1=20001 # This is the endpoint port set in sdp.json for the first OpenVPN service if using UDP
VPNPORT_UDP2=      # This is the endpoint port set in sdp.json for the second OpenVPN service if using UDP
VPNPORT_UDP3=      # This is the endpoint port set in sdp.json for the third OpenVPN service if using UDP

VPNPORT_TCP1=      # This is the endpoint port set in sdp.json for the first OpenVPN service if using TCP
VPNPORT_TCP2=      # This is the endpoint port set in sdp.json for the first OpenVPN service if using TCP
VPNPORT_TCP3=      # This is the endpoint port set in sdp.json for the first OpenVPN service if using TCP

DNS1=              # IP-address to DNS server that is forced to be used on VPN1 (clients on tun0 interface)
DNS2=              # IP-address to DNS server that is forced to be used on VPN2 (clients on tun1 interface)
DNS3=              # IP-address to DNS server that is forced to be used on VPN3 (clients on tun2 interface)

HOSTDNS=true       # Set to true if the exit node have a "bare metal" DNS server like unbound, dnsmasq or bind
                   # and you want to allow VPN clients on tun interfaces to use that DNS server (on 127.0.0.1 port 53)
                   # When the service is run directly on host and not in a container
                   # then  we must use INPUT chain instead of FORWARD

PUBLICDNS=yes      # If set to yes it permits VPN clients to use unencrypted public DNS.
                   # Beware of the risk of man-in-the-middle attacks!

IPRANGE_TUN0=10.11.0.0/16    # The IP address range used by tun0 interface. This is set in dispatcher.ini for first OpenVPN Service
IPRANGE_TUN1=                # The IP address range used by tun1 interface. This is set in dispatcher.ini for second OpenVPN Service
IPRANGE_TUN2=                # The IP address range used by tun2 interface. This is set in dispatcher.ini for third OpenVPN Service
```

Since we are not using docker in this example we can remove these on fw-interfaces a bit down in the script by commenting out the lines like this:
```bash
# Docker containers are allowed to use all outgoing ports everywhere
# iptables -A fw-interfaces -i docker0 -j ACCEPT
# iptables -A fw-interfaces -i br_dns -j ACCEPT
```

And also remove masqerading for these interfaces a bit further down:
```bash
# Docker
# iptables -t nat -A POSTROUTING -s 172.17.0.1/16 -o $EXTIF -j MASQUERADE

# Special docker bridge br_dns used for DNS servers and tinyproxy containers
# iptables -t nat -A POSTROUTING -s 172.28.0.1/24 -o $EXTIF -j MASQUERADE
```
These customizations have already been done in a special supereasynode script example (but still remember to set EXTIF if you use that example script): **NOTE:** _Upload this to github and put link here!_

Now we try to apply the rules by running the script as root using sudo after making the script executable:
```bash
$ chmod +x iptables.sh
$ sudo ./iptables.sh
```
Save the iptables rules to a file rules.v4
```bash
$ sudo iptables-save > rules.v4
```

To make rules stay after reboot we use iptables-persistent. We need to install it:
```bash
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install iptables-persistent
```
Say yes to ipv4 rules and no to ipv6 rules (we have only mada a configuration for ipv4 here).
We can now move our saved rules (already done by package installation but I will show you in case you modify rules):
```bash
$ sudo cp rules.v4 /etc/iptables/rules.v4
```
You could try a remote connection with ssh or PuTTY now to be sure it works before rebooting.
If it works reboot:
```bash
$ sudo reboot
```

**NOTE:** _Shit it did not work to connect after reboot. I guess I have to either try some tools to get access from server web interface at VPS host or simply reinstall the VPS from scratch. Wonder what went wrong?_
After waiting a long time I could log in again...
Resetted rules and rebooted. Then I could access server again directly.
Must made something wrong.

Try again, just using the lethernet example and only change EXTIF and nothing else.
OK it seems that it works but boot is very slow.

Checking logs with
```bash
$ sudo journalctl -xe
```

Found this:
```bash
Jun 14 11:28:39 pl01 cloud-init[717]: Can not apply stage config, no datasource found! Likely bad things to come!
Jun 14 11:28:39 pl01 cloud-init[717]: ------------------------------------------------------------
Jun 14 11:28:39 pl01 cloud-init[717]: Traceback (most recent call last):
Jun 14 11:28:39 pl01 cloud-init[717]:   File "/usr/lib/python3/dist-packages/cloudinit/cmd/main.py", line 343, in main_modules
Jun 14 11:28:39 pl01 cloud-init[717]:     init.fetch(existing="trust")
Jun 14 11:28:39 pl01 cloud-init[717]:   File "/usr/lib/python3/dist-packages/cloudinit/stages.py", line 342, in fetch
Jun 14 11:28:39 pl01 cloud-init[717]:     return self._get_data_source(existing=existing)
Jun 14 11:28:39 pl01 cloud-init[717]:   File "/usr/lib/python3/dist-packages/cloudinit/stages.py", line 252, in _get_data_source
Jun 14 11:28:39 pl01 cloud-init[717]:     pkg_list, self.reporter)
Jun 14 11:28:39 pl01 cloud-init[717]:   File "/usr/lib/python3/dist-packages/cloudinit/sources/__init__.py", line 320, in find_source
Jun 14 11:28:39 pl01 cloud-init[717]:     raise DataSourceNotFoundException(msg)
Jun 14 11:28:39 pl01 cloud-init[717]: cloudinit.sources.DataSourceNotFoundException: Did not find any data source, searched classes: ()
Jun 14 11:28:39 pl01 cloud-init[717]: ------------------------------------------------------------
Jun 14 11:28:39 pl01 systemd[1]: cloud-config.service: Main process exited, code=exited, status=1/FAILURE
Jun 14 11:28:39 pl01 systemd[1]: Failed to start Apply the settings specified in cloud-config.
-- Subject: Unit cloud-config.service has failed
-- Defined-By: systemd
-- Support: https://www.debian.org/support
--
-- Unit cloud-config.service has failed.
--
-- The result is failed.
Jun 14 11:28:39 pl01 systemd[1]: cloud-config.service: Unit entered failed state.
Jun 14 11:28:39 pl01 systemd[1]: cloud-config.service: Failed with result 'exit-code'.

```

What is cloud-config.service?
Check log of it:
```bash
$ sudo journalctl -u cloud-config.service -fe
-- Logs begin at Fri 2019-06-14 11:26:30 CEST. --
Jun 14 11:28:39 pl01 systemd[1]: Starting Apply the settings specified in cloud-config...
Jun 14 11:28:39 pl01 cloud-init[717]: Can not apply stage config, no datasource found! Likely bad things to come!
Jun 14 11:28:39 pl01 cloud-init[717]: ------------------------------------------------------------
Jun 14 11:28:39 pl01 cloud-init[717]: Traceback (most recent call last):
Jun 14 11:28:39 pl01 cloud-init[717]:   File "/usr/lib/python3/dist-packages/cloudinit/cmd/main.py", line 343, in main_modules
Jun 14 11:28:39 pl01 cloud-init[717]:     init.fetch(existing="trust")
Jun 14 11:28:39 pl01 cloud-init[717]:   File "/usr/lib/python3/dist-packages/cloudinit/stages.py", line 342, in fetch
Jun 14 11:28:39 pl01 cloud-init[717]:     return self._get_data_source(existing=existing)
Jun 14 11:28:39 pl01 cloud-init[717]:   File "/usr/lib/python3/dist-packages/cloudinit/stages.py", line 252, in _get_data_source
Jun 14 11:28:39 pl01 cloud-init[717]:     pkg_list, self.reporter)
Jun 14 11:28:39 pl01 cloud-init[717]:   File "/usr/lib/python3/dist-packages/cloudinit/sources/__init__.py", line 320, in find_source
Jun 14 11:28:39 pl01 cloud-init[717]:     raise DataSourceNotFoundException(msg)
Jun 14 11:28:39 pl01 cloud-init[717]: cloudinit.sources.DataSourceNotFoundException: Did not find any data source, searched classes: ()
Jun 14 11:28:39 pl01 cloud-init[717]: ------------------------------------------------------------
Jun 14 11:28:39 pl01 systemd[1]: cloud-config.service: Main process exited, code=exited, status=1/FAILURE
Jun 14 11:28:39 pl01 systemd[1]: Failed to start Apply the settings specified in cloud-config.
Jun 14 11:28:39 pl01 systemd[1]: cloud-config.service: Unit entered failed state.
Jun 14 11:28:39 pl01 systemd[1]: cloud-config.service: Failed with result 'exit-code'.
```

Hmmm. Check service status
```bash
lthn@pl01:~$ systemctl status cloud-config.service
● cloud-config.service - Apply the settings specified in cloud-config
   Loaded: loaded (/lib/systemd/system/cloud-config.service; enabled; vendor preset: enabled)
   Active: failed (Result: exit-code) since Fri 2019-06-14 11:28:39 CEST; 15min ago
  Process: 717 ExecStart=/usr/bin/cloud-init modules --mode=config (code=exited, status=1/FAILURE)
 Main PID: 717 (code=exited, status=1/FAILURE)

```

Maybe something with this?
https://docs.ovh.com/gb/en/public-cloud/changing_the_hostname_of_an_instance/

I had not set 
`preserve_hostname: true`
So I chahged that checked the /etc/hostname and /etc/hosts
Did not seem to have changed since I edited them.
Maybe some other problem with /etc/cloud/cloud.cfg ?

I could login using KVM...

I am stuck. Why does not iptables work on OVH VPS?

I got n idea. Maybe it is a startup order problem of services. When no iptables are applied everything works. If iptables are applied manually after boot everything works. But when iptables are applied it breaks ssh login and breaks cloud.config.service. A possible solution could be to make sure iptables is autostarted after cloud-config is completed. After some investigation I found that netfilter.persistent.service is the one that controls iptables-persistent setup.

```bash
$ systemctl status netfilter-persistent.service
● netfilter-persistent.service - netfilter persistent configuration
   Loaded: loaded (/lib/systemd/system/netfilter-persistent.service; enabled; vendor preset: enabled)
   Active: active (exited) since Fri 2019-06-14 12:34:23 CEST; 1h 35min ago
  Process: 490 ExecStart=/usr/sbin/netfilter-persistent start (code=exited, status=0/SUCCESS)
 Main PID: 490 (code=exited, status=0/SUCCESS)
    Tasks: 0 (limit: 4915)
   CGroup: /system.slice/netfilter-persistent.service
```

Take a look at the unit file
```bash
$ cat /lib/systemd/system/netfilter-persistent.service
[Unit]
Description=netfilter persistent configuration
DefaultDependencies=no

Before=network-pre.target
Wants=network-pre.target

Wants=systemd-modules-load.service local-fs.target
After=systemd-modules-load.service local-fs.target

Conflicts=shutdown.target
Before=shutdown.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/sbin/netfilter-persistent start
ExecStop=/usr/sbin/netfilter-persistent stop

[Install]
WantedBy=multi-user.target

```
And we also take a look at cloud-config.service

```bash
$ cat /lib/systemd/system/cloud-config.service
[Unit]
Description=Apply the settings specified in cloud-config
After=network-online.target cloud-config.target
Wants=network-online.target cloud-config.target

[Service]
Type=oneshot
ExecStart=/usr/bin/cloud-init modules --mode=config
RemainAfterExit=yes
TimeoutSec=0

# Output needs to appear in instance console output
StandardOutput=journal+console

[Install]
WantedBy=cloud-init.target
```
network-pre.target is before network-online.target so netfilter is started before cloud-config. Hmmm. Maybe we can make a customized netfilter service and try to run it after cloud-init. Since cloud-init is type oneshot I could just set the customized netfilter service to start after it.

```bash
$ sudo cp /lib/systemd/system/netfilter-persistent.service /etc/systemd/system/custom-netfilter-persistent.service
$ sudo systemctl disable netfilter-persistent.service
$ sudo nano /etc/systemd/system/custom-netfilter-persistent.service
```
Make it look like this:

```bash
[Unit]
Description=customized netfilter persistent configuration
DefaultDependencies=no

Wants=cloud-config.service
After=cloud-config.service

Conflicts=shutdown.target
Before=shutdown.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/sbin/netfilter-persistent start
ExecStop=/usr/sbin/netfilter-persistent stop

[Install]
WantedBy=multi-user.target
```

Enable custom-netfilter-persistent.service
```bash
$ sudo systemctl enable custom-netfilter-persistent.service
```

Run iptables.sh, save to make persistent. Then reboot.
```bash
$ sudo ./iptables.sh
$ sudo iptables-save > rules.v4
$ sudo cp rules.v4 /etc/iptables/rules.v4
$ sudo reboot
```

```