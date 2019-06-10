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
Since we are not using a local daemon we need to change DAEMONHOST. Also it is recommended to change the RPCLOGIN to something else. We do also need to change the wallet file name because we changed it in the deploy script. WALLETPASS should be set to same as the password for the wallet. Here is an example how we may do it:
```bash
LETHEANWALLET=/var/lib/lthn/supereasynode
RPCPORT=13660

# To redirect to global daemon
DAEMONHOST=sync.lethean.io
#DAEMONHOST=localhost

RPCLOGIN="ajkldfhkl:s94rmkkf"

WALLETPASS="sdriuwe589ns9e8"
```
Then we also need to tell the dispatcher to use these settings. This is made by editing the /etc/lthn/dispatcher.ini file
```bash
$ sudo nano /etc/lthn/dispatcher.ini
```
The file looks something like this before editing
```bash
[global]
;log-level=DEBUG
ca=/etc/lthn/ca/certs/ca.cert.pem
provider-id=2e2573577e9b6c924b500ed45019efefb24c9c0fe1f07d9e17b5a04aacf4a76e
provider-key=690c1a59ca4b2d4b1da2008278f76070decd1b4e59df6544cf565984e892e824
provider-name=Provider
provider-terms=Some Terms

wallet-address=iz4GWcmt8BVbct3GhaEBNAJBknfb2yL1iQkCcfDgnEm2g3q7UrwukXoMteJGhUyFAyME6QNMFJddQ1jUdJBEQR6U2jQi1Z2zn
wallet-username=user
wallet-password=pass

[service-1A]
name=Proxy
backend_proxy_server=localhost:8888
crt=/etc/lthn/ca/certs/ha.cert.pem
key=/etc/lthn/ca/private/ha.key.pem
crtkey=/etc/lthn/ca/certs/ha.both.pem
endpoint=127.0.0.1

[service-1B]
crt=/etc/lthn/ca/certs/vpn.cert.pem
key=/etc/lthn/ca/private/vpn.key.pem
crtkey=/etc/lthn/ca/certs/vpn.both.pem
reneg=60
enabled=false

```
We need to change wallet-username and wallet-password to correspond with the settings in /etc/default/lethean-wallet-vpn-rpc.
We may also change the provider-name and provider-terms (not sure if used but still).
We should also change "localhost" to "127.0.0.1" in backend_proxy_server variable because I have seen that tinyproxy might have issues and not work correctly if we don't do that.

So after editing our dispatcher.ini file should look like this
```bash
[global]
;log-level=DEBUG
ca=/etc/lthn/ca/certs/ca.cert.pem
provider-id=2e2573577e9b6c924b500ed45019efefb24c9c0fe1f07d9e17b5a04aacf4a76e
provider-key=690c1a59ca4b2d4b1da2008278f76070decd1b4e59df6544cf565984e892e824
provider-name=SuperEasyNode
provider-terms=See https://www.extremenet.com

wallet-address=iz4GWcmt8BVbct3GhaEBNAJBknfb2yL1iQkCcfDgnEm2g3q7UrwukXoMteJGhUyFAyME6QNMFJddQ1jUdJBEQR6U2jQi1Z2zn
wallet-username=ajkldfhkl
wallet-password=s94rmkkf

[service-1A]
name=Proxy
backend_proxy_server=127.0.0.1:8888
crt=/etc/lthn/ca/certs/ha.cert.pem
key=/etc/lthn/ca/private/ha.key.pem
crtkey=/etc/lthn/ca/certs/ha.both.pem
endpoint=127.0.0.1

[service-1B]
crt=/etc/lthn/ca/certs/vpn.cert.pem
key=/etc/lthn/ca/private/vpn.key.pem
crtkey=/etc/lthn/ca/certs/vpn.both.pem
reneg=60
enabled=false

```
**NOTE:** _The naming of the variables wallet-username and wallet-password is confusing. It is not actually the wallet password we set, it is the RPC password and RPC username. RPC stands for Remote Programming Client and is used to programmatically control the wallet from another program. To prevent abuse by malware we set RPC user and pass that other software need to provide in order to remote control the wallet in the settings. This is the configuration of the dispatcher to be able to talk with wallet RPC so this is why the settings must be the same as in RPC configuration._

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
This should load html code that should fill your screen with text.
If that works the proxy can be used by lethean-vpn, as specified in dispatcher.ini file.
Double check that you changed to this line in dispatcher.ini to avoid issues with tinyproxy (127.0.0.1 instead of localhost). See previous section about dispatcher.ini

backend_proxy_server=127.0.0.1:8888

## Configure the sdp.json file

SDP is an abbreviation for Service Description Protocol and the sdp.json file cointains data of the services that are provided by the exit node. We need to customize the content of this file to describe the exit node and the services.

```bash
$ sudo nano /etc/lthn/sdp.json
```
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
"protocolVersion": Don't change this
### Provider description
"provider": Information regarding your provider. See description of fields below.

"certificates": Don't change. These are generated by the deploy script.

"id": This is the Provider ID. Should be the same as the content of the file /etc/lthn/provider.public and is set by the deploy script so you should not need to change it.

"name": You should change this, otherwise the node will be called "EasyProvider" in exit node list in the wallet and on nodes.lethean.io. In our example we call it "SuperEasyNode".

"nodeType": commercial or residential. Set the same as in dispatcher.ini. This is currently only for information and does not affect the function of your node. Default is residential which means it is located at home. If you rent a server I think commercial is more accurate. Or perhaps it means if you run it as company or privately? I am not sure but it does not matter much for now.

"terms": Should be set same as in dispatcher.ini. It is the terms of usage of your exit node. Maybe could e a link to a description on your website or a short text. I don't think it is used anywhere yet.

"wallet": This is the wallet address to where users of your exit node pay for usage. This is also set by the deploy script and should only be changed if you manually replace the wallet afterwards. In our example it is the same address as the contents of the /var/lib/lthn/supereasynode.address.txt file. If you never changed wallet file in the deploy script variables it would be /var/lib/lthn/wallet.address.txt

### Services description

"services": This field describes the services on the exit node. Can be one or more proxy and VPN services. Default is one proxy service. You need to edit some fields to match your exit node. See below.

"allowRefunds": This is not implemented yet so don't change it. Keep it set to false.

"certificates": I never change this but I think it is possible to generate different certificates and choose which one to use here. Just keep it and don't change this field unless you really know what you are doing :-)

"cost": The price of the service in LTHN per minute. Change this to the price you wan't your customers to pay for this service.

"disable": This field is set to false before uploading the sdp.json file to have the service visible in GUI wallet and on nodes.lethean.io. To remove your service you set this field to true and upload sdp.json again. Keep this in mind in case you want to reinstall your exit node, generating new certificates or quit your node from being published. You need to disable it and upload before removing the installation on your exit node. If not there will be a non-working exit node published in the wallet which is bad. In time it will be removed if you don't pay subscription but keep it clean please! Also if doing maintenance it is good to first disable the exit node before stopping the services. After maintenance you enable it again when everything is working.

"downloadSpeed": This is information to your users what the download speed in bits/second is. This setting does not affect the speed of your exit node, it is information only. So test your node and adjust to the real speed your users normally can get. To set 10 Mbit/s set it to 10000000

"firstPrePaidMinutes": This is the first payment period. It should be at least 30 minutes to make your node work properly. The default setting of 10 is too low. The price of the first payment will be this value multiplicated with the price setting. Keep in mind that each payment have a transfer fee (currently around 0.1 LTHN/min) so in order to make the exit node get most of the payments you should make sure that each payment is not too low. I recommend at least 1 LTHN per payment. So if price is set to 0.001 LTHN / min the payment period should be at least 1000 minutes. Otherwise a big part of customers payments would be lost as fees to miners. The fees could change in future, especially if "bulletproofs" is implemented from Monero.

"firstVerificationsNeeded": This is how many blockchain verifications is needed to accept the payment for the first payment. This value must be set to 0 to make the exit node connect fast enough. Don't change this to anything else than 0!

"id": This is the identification of this particular service. It is two characters, first is a digit second is a letter. I am not sure if hexadecimal (0-9, A-F) or if just digit and letter. I should ask this or look in source code to know for sure. I have used 1A, 1B, 1C, 1D, 2A, 2B and 2C without problems. You can leave this as "1A" for your first service. Only need to change this when having multiple services on one exit node.

"name": This is a description of the service. There is a limitation of the length (I think 32 characters max) and what characters that are allowed. You will get error message when uploading sdp.json if not set properly. Use it to let your users know what this service do. Many just leave it as Proxy or VPN but maybe you have some special thing you want to describe like "superfast proxy", "adblock" or whatever. The text is visible in GUI wallet and on nodes.lethean.io below the provider name.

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
wallet-username=ajkldfhkl
wallet-password=s94rmkkf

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
● lethean-vpn-server.service - LTHN VPN server
   Loaded: loaded (/lib/systemd/system/lethean-vpn-server.service; disabled; vendor preset: enabled)
   Active: failed (Result: exit-code) since Sat 2019-06-08 11:29:45 CEST; 1min 32s ago
  Process: 5234 ExecStopPost=/bin/rm -f /var/run/lthn/lthnvpnd.pid (code=exited, status=0/SUCCESS)
  Process: 5229 ExecStart=/usr/bin/lthnvpnd $LTHNVPND_ARGS (code=exited, status=1/FAILURE)
 Main PID: 5229 (code=exited, status=1/FAILURE)
```
Here it failed. We can examine the log in realtime using this command:
```bash
$ sudo journalctl -u lethean-vpn-server.service -fe
```
Depending on your problem it may show different results than we got here. But here is what it reported:
```bash
Jun 08 11:29:45 pl01 lthnvpnd[5229]: INFO:audit:action=START,obj=lthnvpnd,type=SERVICE,
Jun 08 11:29:45 pl01 lthnvpnd[5229]: Traceback (most recent call last):
Jun 08 11:29:45 pl01 lthnvpnd[5229]:   File "/usr/bin/lthnvpnd", line 182, in <module>
Jun 08 11:29:45 pl01 lthnvpnd[5229]:     main(sys.argv[1:])
Jun 08 11:29:45 pl01 lthnvpnd[5229]:   File "/usr/bin/lthnvpnd", line 112, in main
Jun 08 11:29:45 pl01 lthnvpnd[5229]:     pf = open(config.CONFIG.PIDFILE,"w")
Jun 08 11:29:45 pl01 lthnvpnd[5229]: FileNotFoundError: [Errno 2] No such file or directory: '//var/run/lthn/lthnvpnd.pid'
Jun 08 11:29:45 pl01 systemd[1]: lethean-vpn-server.service: Main process exited, code=exited, status=1/FAILURE
Jun 08 11:29:45 pl01 systemd[1]: lethean-vpn-server.service: Unit entered failed state.
Jun 08 11:29:45 pl01 systemd[1]: lethean-vpn-server.service: Failed with result 'exit-code'.
Jun 08 11:29:45 pl01 systemd[1]: lethean-vpn-server.service: Service hold-off time over, scheduling restart.
Jun 08 11:29:45 pl01 systemd[1]: Stopped LTHN VPN server.
Jun 08 11:29:45 pl01 systemd[1]: lethean-vpn-server.service: Start request repeated too quickly.
Jun 08 11:29:45 pl01 systemd[1]: Failed to start LTHN VPN server.
Jun 08 11:29:45 pl01 systemd[1]: lethean-vpn-server.service: Unit entered failed state.
Jun 08 11:29:45 pl01 systemd[1]: lethean-vpn-server.service: Failed with result 'exit-code'.
```
Press Ctrl-C to stop the live view of the systemd unit log.
The error we got was 
```bash
FileNotFoundError: [Errno 2] No such file or directory: '//var/run/lthn/lthnvpnd.pid'
```
We can stop the lethean-vpn-server.service:
```bash
$ sudo systemctl stop lethean-vpn-server.service
```
Now let's examine the lethean-vpn-server.service systemd unit file (that configures how the service is run):
```bash
$ cat /lib/systemd/system/lethean-vpn-server.service 
[Unit]
Description=LTHN VPN server
ConditionPathExists=/usr/bin/lthnvpnd
After=syslog.target

[Service]
EnvironmentFile=/etc/default/lethean-vpn-server
Type=simple
ExecStart=/usr/bin/lthnvpnd $LTHNVPND_ARGS
ExecStopPost=/bin/rm -f /var/run/lthn/lthnvpnd.pid
User=lthn
Restart=always
StandardOutput=syslog
StandardError=syslog
PIDFile=/var/run/lthn/lthnvpnd.pid

[Install]
WantedBy=multi-user.target
```
The error complained about the file PIDFile. Maybe there is a permission problem? The service is run as user lthn. Can the user lthn create this PIDFile? We take a look in the directory /var/run
```bash
$ ls -al /var/run
lrwxrwxrwx 1 root root 4 Feb 24 11:42 /var/run -> /run
```
It is just saying that /var/run is a symlink to /run directory.
Well we change directory to /var/run and take a look again:
```bash
$ cd /var/run
$ ls -al
total 28
drwxr-xr-x 20 root      root       600 Jun  7 12:27 .
drwxr-xr-x 22 root      root      4096 Jun  4 18:05 ..
-rw-------  1 root      root         0 Jun  4 18:05 agetty.reload
drwxr-xr-x  2 root      root        80 Jun  4 18:05 blkid
drwxr-xr-x  2 root      root       160 Jun  4 18:05 cloud-init
drwxr-xr-x  2 root      root        80 Jun  4 18:05 console-setup
-rw-r--r--  1 root      root         4 Jun  4 18:05 crond.pid
----------  1 root      root         0 Jun  4 18:05 crond.reboot
drwxr-xr-x  2 root      root        60 Jun  4 18:05 dbus
-rw-r--r--  1 root      root         4 Jun  4 18:05 dhclient.ens3.pid
drwxrwsr-x  2 haproxy   haproxy     40 Jun  4 18:05 haproxy
lrwxrwxrwx  1 root      root        25 Jun  4 18:05 initctl -> /run/systemd/initctl/fifo
drwxr-xr-x  2 root      root        80 Jun  4 18:05 initramfs
drwxrwxrwt  3 root      root        60 Jun  4 18:05 lock
drwxr-xr-x  3 root      root        60 Jun  4 18:05 log
-rw-r--r--  1 root      root        76 Jun  7 12:27 motd.dynamic
drwxr-xr-x  2 root      root        60 Jun  4 18:05 mount
drwxr-xr-x  2 root      root       120 Jun  4 18:05 network
drwxr-xr-x  2 root      root        40 Jun  4 18:05 openvpn
-rw-r--r--  1 root      root         3 Jun  4 18:05 rsyslogd.pid
drwxr-xr-x  2 root      root        40 Jun  4 18:05 sendsigs.omit.d
lrwxrwxrwx  1 root      root         8 Jun  4 18:05 shm -> /dev/shm
drwxr-xr-x  2 root      root        40 Jun  4 18:05 sshd
-rw-r--r--  1 root      root         4 Jun  4 18:05 sshd.pid
drwxr-xr-x 17 root      root       440 Jun  5 18:30 systemd
drwxr-x---  2 tinyproxy tinyproxy   60 Jun  5 18:30 tinyproxy
drwxr-xr-x  2 root      root        60 Jun  4 18:05 tmpfiles.d
drwxr-xr-x  7 root      root       160 Jun  7 10:20 udev
drwxr-xr-x  2 root      root        40 Jun  4 18:05 user
-rw-rw-r--  1 root      utmp      2304 Jun  7 12:27 utmp
```
There is no lthn directory there and the /var/run directory itself is owned by root user and no other user have write permissions to create directories or files there. Not sure if this is what caused the issue. We can try to run lthnvpnd manually (this is the lethean-vpn dispatcher which is called by lethean-vpn-server.service). If it works to run it manually then the problem is with systemd service setup and not the dispatcher setup.

```bash
$ lthnvpnd 
INFO:audit:action=START,obj=lthnvpnd,type=SERVICE,
Traceback (most recent call last):
  File "/usr/bin/lthnvpnd", line 182, in <module>
    main(sys.argv[1:])
  File "/usr/bin/lthnvpnd", line 112, in main
    pf = open(config.CONFIG.PIDFILE,"w")
FileNotFoundError: [Errno 2] No such file or directory: '//var/run/lthn/lthnvpnd.pid'
```
The same error here. We can try run it manually in debug mode to get more detaled output.
```bash
$ lthnvpnd -l DEBUG
```
**NOTE:** _-l is lowercase L, not uppercase i or digit one_

In this case we got the exact same output as without debug mode. We can try to manually create the directory /var/run/lthn and give lthn user and group the ownership of the directory.
```bash
$ sudo mkdir /var/run/lthn
$ sudo chown lthn:lthn /var/run/lthn
```
Now we try again to run lthnvpnd manually.
```bash
$ lthnvpnd
INFO:audit:type=SERVICE,action=START,obj=lthnvpnd,
WARNING:lthnvpnd:Unknown parameter endpoint for service 1A
WARNING:lthnvpnd:Unknown parameter enabled for service 1A
INFO:audit:type=SERVICE,serviceid=1A,action=START,cmd='/usr/sbin/haproxy -Ds -p //var/lib/lthn/proxy_1A/pid -f //var/lib/lthn/proxy_1A/cfg',
```
This time it started. It gives a warning about an unknown parameter but I have seen this before. It is normal and have never caused problems. I am not sure what the unknown parameter is. Stop the manual run by pressing Ctrl-C.

Now we can try to run the lethean-vpn-server.service again.
```bash
$ sudo systemctl start lethean-vpn-server.service
```
Then check the status of the service:
```bash
$ systemctl status lethean-vpn-server.service
● lethean-vpn-server.service - LTHN VPN server
   Loaded: loaded (/lib/systemd/system/lethean-vpn-server.service; disabled; vendor preset: enabled)
   Active: active (running) since Sat 2019-06-08 12:21:48 CEST; 22s ago
  Process: 5234 ExecStopPost=/bin/rm -f /var/run/lthn/lthnvpnd.pid (code=exited, status=0/SUCCESS)
 Main PID: 5576 (lthnvpnd)
    Tasks: 4 (limit: 4915)
   CGroup: /system.slice/lethean-vpn-server.service
           ├─5576 /usr/bin/python3 /usr/bin/lthnvpnd
           ├─5580 /usr/sbin/haproxy-master
           ├─5581 /usr/sbin/haproxy -Ds -p //var/lib/lthn/proxy_1A/pid -f //var/lib/lthn/proxy_1A/cfg
           └─5586 /usr/bin/python3 /usr/bin/lthnvpnd

Jun 08 12:21:48 pl01 systemd[1]: Started LTHN VPN server.
Jun 08 12:21:49 pl01 lthnvpnd[5576]: INFO:audit:obj=lthnvpnd,action=START,type=SERVICE,
Jun 08 12:21:49 pl01 lthnvpnd[5576]: WARNING:lthnvpnd:Unknown parameter endpoint for service 1A
Jun 08 12:21:49 pl01 lthnvpnd[5576]: WARNING:lthnvpnd:Unknown parameter enabled for service 1A
Jun 08 12:21:49 pl01 lthnvpnd[5576]: INFO:audit:serviceid=1A,action=START,type=SERVICE,cmd='/usr/sbin/haproxy -Ds -p //var/lib/lthn/proxy_1A/pid -f //var/lib/lthn/proxy_1A/cfg',
```
This time it started correctly.
Now we enable the service to make it autostart at boot.
```bash
$ sudo systemctl enable lethean-vpn-server.service
Created symlink /etc/systemd/system/multi-user.target.wants/lethean-vpn-server.service → /lib/systemd/system/lethean-vpn-server.service.
```

OK. This is a known issue and solved here:
https://github.com/LetheanMovement/lethean/commit/ec64475004554bcb748f085d49f93a5b3e2a345c
It was probably not yet implemented in the package I used.
So I try to solve it by doing this manually:

```bash
$ sudo chown lthn:lthn /var/run/lthn -R
$ sudo chmod 770 /var/run/lthn
$ touch /var/run/lthn/.keep
```

We should later check that it starts correctly after reboot but now we continue with exit node setup.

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
However I got problems with following issues:
A known bug: https://github.com/LetheanMovement/lethean-vpn/issues/102
Start order of services: https://github.com/LetheanMovement/lethean-vpn/issues/109

After fixing (or doing workarounds) it worked after reboot.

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

RPCLOGIN="ajkldfhkl:s94rmkkf"

WALLETPASS="sdriuwe589ns9e8"
```
Restart the lethean-wallet-vpn-rpc.service and lethean-vpn-server.service.
```bash
$ sudo systemctl restart lethean-wallet-vpn-rpc.service
$ sudo systemctl restart lethean-vpn-server.service
```
