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

**EDITORS NOTE:** _lthn user is created when installing packages so this step may not be necessary if we install the software packages first. However you should still run the system as a normal user with a password so you might very well do it as the lthn user anyway._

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
Debian have a nasty habit of enable daemons when istalling them. We take a look and see what is running after the installation:
```bash
$ sudo systemctl status
```

On this server we got following result:
```bash
lthn@pl01:~$ systemctl status
● pl01
    State: running
     Jobs: 0 queued
   Failed: 0 units
    Since: Tue 2019-06-04 16:30:42 CEST; 1h 20min ago
   CGroup: /
           ├─init.scope
           │ └─1 /sbin/init
           └─system.slice
             ├─systemd-timesyncd.service
             │ └─502 /lib/systemd/systemd-timesyncd
             ├─dbus.service
             │ └─720 /usr/bin/dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation
             ├─ssh.service
             │ ├─ 735 /usr/sbin/sshd -D
             │ ├─ 763 sshd: lthn [priv]
             │ ├─ 769 sshd: lthn@pts/0
             │ ├─ 770 -bash
             │ ├─1005 sshd: lthn [priv]
             │ ├─1011 sshd: lthn@pts/1
             │ ├─1012 -bash
             │ ├─2469 systemctl status
             │ └─2470 systemctl status
             ├─system-serial\x2dgetty.slice
             │ └─serial-getty@ttyS0.service
             │   └─732 /sbin/agetty --keep-baud 115200,38400,9600 ttyS0 vt220
             ├─system-getty.slice
             │ └─getty@tty1.service
             │   └─731 /sbin/agetty --noclear tty1 linux
             ├─systemd-logind.service
             │ └─727 /lib/systemd/systemd-logind
             ├─haproxy.service
             │ ├─2259 /usr/sbin/haproxy-systemd-wrapper -f /etc/haproxy/haproxy.cfg -p /run/haproxy.pid
             │ ├─2262 /usr/sbin/haproxy-master
             │ └─2264 /usr/sbin/haproxy -f /etc/haproxy/haproxy.cfg -p /run/haproxy.pid -Ds
             ├─tinyproxy.service
             │ ├─2049 /usr/sbin/tinyproxy
             │ ├─2052 /usr/sbin/tinyproxy
             │ ├─2055 /usr/sbin/tinyproxy
             │ ├─2056 /usr/sbin/tinyproxy
             │ ├─2057 /usr/sbin/tinyproxy
             │ ├─2058 /usr/sbin/tinyproxy
             │ ├─2059 /usr/sbin/tinyproxy
             │ ├─2060 /usr/sbin/tinyproxy
             │ ├─2062 /usr/sbin/tinyproxy
             │ ├─2064 /usr/sbin/tinyproxy
             │ └─2065 /usr/sbin/tinyproxy
             ├─cron.service
             │ └─725 /usr/sbin/cron -f
             ├─systemd-udevd.service
             │ └─481 /lib/systemd/systemd-udevd
             ├─rsyslog.service
             │ └─2462 /usr/sbin/rsyslogd -n
             ├─networking.service
             │ └─647 /sbin/dhclient -4 -v -pf /run/dhclient.ens3.pid -lf /var/lib/dhcp/dhclient.ens3.leases -I -df /var/lib/dhcp/dhclient6.ens3.leases ens3
             └─systemd-journald.service
               └─460 /lib/systemd/systemd-journald
```
Tinyproxy is used for the Proxy service but we have not installed a firewall yet and we don't want people to use tinyproxy unathorized so we should disable and stop that for now. Haproxy is started by lethean-vpn so we don't need that service running in background. Se we disable and stop tinyproxy and haproxy services. In my personal opinion a service should always be manually configured before being started so debian is doing this wrong when autostarting them.

```bash
$ sudo systemctl stop haproxy.service
$ sudo systemctl stop tinyproxy.service
$ sudo systemctl disable haproxy.service
$ sudo systemctl disable tinyproxy.service
```

Let's check them:
```bash
$ systemctl status haproxy.service
● haproxy.service - HAProxy Load Balancer
   Loaded: loaded (/lib/systemd/system/haproxy.service; disabled; vendor preset: enabled)
   Active: inactive (dead)
     Docs: man:haproxy(1)
           file:/usr/share/doc/haproxy/configuration.txt.gz
```

We see that the service is disabled and inactive. Check tinyproxy service in the same way:
```bash
$ systemctl status tinyproxy.service
```
It should also be disabled and not running.

**EDITORS NOTE:** _Later I discovered the deploy script takes care of this. It is more a habit of me as Arch Linux user to check this kind of stuff. It seems not strictly necessary and complicates this guide so I will probably remove the check of services above and maybe do it after running the deploy script instead._

By now we should be able to start the lethean VPN client lthnvpnc, just to check that things are installed.
We could list the existing exit nodes:
```bash
$ lthnvpnc list
```
And the result was:
```bash
lthnvpnc: error: File not found: //etc/lthn/dispatcher.ini
```
So the VPN clients needs this configuration file?
There is no mandatory client configuration in this file so we try create an empty one.
```bash
sudo touch /etc/lthn/dispatcher.ini
```
Yes now it works to list exit nodes:
```bash
$ lthnvpnc list
```
So it looks like that the client part of lethean-vpn is functional.

If you want to play with the VPN client lthnvpnc you would need a wallet too. On a remote server we could open the command line wallet in one window (using Another terminal window with ssh remote Connection to the exit node or PuTTY or even tmux to switch windows) and the lthnvpnc in another window.

**NOTE:** _If you connect with VPN on a remote server you will probably lock yourself out. On remote Machines you can test proxies without risk but OpenVPN clients need special setup to not block ssh, web servers and other stuff running on the same machine._

For the exit node we would also need the lethean-wallet-vpn-rpc program so we install these packages.
```bash
sudo apt-get install lethean-wallet-cli lethean-wallet-vpn-rpc tmux
```
## Run the deploy script (remove this section)
We use wget to download the install script. You may need to install wget first. On my server it was already installed.
```bash
$ wget https://raw.githubusercontent.com/LetheanMovement/lethean-vpn/develop/debian/lthn-easy-deploy-node.sh
```
Then make the script executable
```bash
$ chmod +x lthn-easy-deploy-node.sh
```
Run the script:
Then make the script executable
```bash
$ ./lthn-easy-deploy-node.sh
```
The script does some stuff like create wallet, generate certificates and other configuration. At the end of the run I got following output:
```bash
ERROR:root:Missing SDP file//etc/lthn/sdp.json
ERROR:root:Missing SDP file//etc/lthn/sdp.json
Your providerid keys are stored in files build/etc/provider.private, build/etc/provider.public, build/etc/provider.seed.
You must edit your ini file.
cp: cannot stat 'conf/lthnvpnd.service': No such file or directory

Intense-vpn configured.
Python bin:   /usr/bin/python3
pip bin:      /usr/bin/pip3
sudo bin:     /usr/bin/sudo
Openssl bin:  /usr/bin/openssl
Openvpn bin:  /usr/sbin/openvpn
HAproxy bin:  /usr/sbin/haproxy
Prefix:       /
Bin dir:      /usr/bin/
Conf dir:     /etc/lthn/
CA dir:       /etc/lthn/ca/
Data dir:     /var/lib/lthn/
Temp dir:     /tmp/
Run as user:  lthn
Run as group: lthn
Server:       1
Client:       1

dispatcher.ini already exists! Stopping. To continue, remove old /etc/lthn/dispatcher.ini and run again by yourself!
```
We got some error messages here.
The last one "dispatcher.ini already exists!" is probably because I created that empty dispatcher.ini file earlier when I tried to list exit node providers with lthnpnc. So we should not do that before running the deploy script when installing an exit node.

Please take a copy of the full output of this script. It contains some information you might need, for instance how to recover the wallet it created. There may be an install log somewhere containing this. **NOTE: Check if there is!**

```bash
ERROR:root:Missing SDP file//etc/lthn/sdp.json
```
This one is not very serious, we can create sdp.json later but the script usually do create this configuration file. Something is not right here.

```bash
Your providerid keys are stored in files build/etc/provider.private, build/etc/provider.public, build/etc/provider.seed.
```
I do not have any build directory in my home directory /home/lthn.
So I have probably made it wrong somehow. This script is already installed somewhere by the lethean-vpn package?
Let's check it:
```bash
$ which lthn-easy-deploy-node.sh
/usr/bin/lthn-easy-deploy-node.sh
```
Aha :-)
I did it wrong because of old habits. We should not download the script, we should use the one that got installed by the software package! Wonder how I can clean out the stuff generated by my script run?
First I remove my copy of the script:
```bash
$ rm ~/lthn-easy-deploy-node.sh
```
Then look at the installed version:
```bash
$ cat /usr/bin/lthn-easy-deploy-node.sh
```
At the beginning of the script I can see that it must be run as root or maybe as alernative as lthn user but then if it is run as lthn user it will not disable the haproxy and openvpn services? It is probably intended to be run as root (using sudo). It checks if user is root then it set up services as lthn user and if not lthn user then say it must be run as root. But what if it is run as lthn user to start with?

Then it set up defaults. "Can be overriden by env variables". My habit is to edit the deploy script with my own defaults, however here it is installed as root. I should probably use env variables then. This part of the script is important:
```bash
# Set defaults. Can be overriden by env variables
[ -z "$LTHNPREFIX" ] && LTHNPREFIX=/
[ -z "$PROVIDERID" ] && PROVIDERID=""
[ -z "$PROVIDERKEY" ] && PROVIDERKEY=""
[ -z "$DAEMON_HOST" ] && DAEMON_HOST="sync.lethean.io"
[ -z "$WALLETFILE" ] && WALLETFILE="/var/lib/lthn/wallet"
[ -z "$WALLETPASS" ] && WALLETPASS="walletpass"
[ -z "$CAPASS" ] && CAPASS=1234
[ -z "$CACN" ] && CACN=ITNSFakeNode
[ -z "$ENDPOINT" ] && ENDPOINT="1.2.3.4"
[ -z "$PORT" ] && PORT="8080"
[ -z "$PROVTYPE" ] && PROVTYPE="residential"

if [ -z "$DAEMON_HOST" ]; then
  DAEMON_ARG=""
else
  DAEMON_ARG="--daemon-host $DAEMON_HOST"
fi

export LTHNPREFIX BRANCH CAPASS CACN ENDPOINT PORT PROVTYPE WALLET EMAIL DAEMON_BIN_URL DAEMON_HOST WALLETPASS PROVIDERID PROVIDERKEY ZABBIX_SERVER ZABBIX_PSK ZABBIX_PORT ZABBIX_META USER HOME HTTP_PROXY HTTPS_PROXY
```
All these variables should be set with your specific settings for this edit node. It is possible to manually edit stuff later but if Everything is set up correctly to start with then it is a lot easier. Especially passwords should be changed before running the script so at least WALLETPASS and CAPASS should be changed (otherwise you must recreate wallet and certificates later with your own password because of security reasons).

Also we can spot some errors here. The export line should probably have WALLETFILE instead of WALLET. BRANCH and DAEMON_BIN_URL is not used when installing from packages. I am not sure about the ZABBIX variables, not used zabbix yet but they are not set in the script before the export line so they looks redundant. Anyway the WALLETFILE variable is missing in the export line.

We can also see that if DAEMON_HOST is not an empty string it will use a remote sync node. It is default setup to use sync.lethean.io. If you want to run a local deamon you should change this to an empty string. You might have your own daemon running on some other server, then you can set up this server to be a remote sync node and you can use it as alternative to sync.lethean.io. Running your own daemon requires fast disc drive, preferrably SSD and a fast CPU. It also need a lot of space on your system disc so the disc should not be too small.

We continue to look in the script and we find this:
```bash
#rm -rf /tmp/lthn-easy
mkdir -p /tmp/lthn-easy
cd /tmp/lthn-easy
mkdir -p conf

```
The first line is commented out. But if running this script again you might want to clean this directory to make a fresh setup. Anyway we can see it store some stuff in /tmp/lthn-easy directory and since it is in /tmp it is a temporary directory. It also create the subdirectory conf. I previously had an error "cp: cannot stat 'conf/lthnvpnd.service': No such file or directory" when I first run the script. Could it be related? Or maybe it was because I run not as root.

Anyway let's take a look in /tmp/lthn-easy/ directory:
```bash
~$ ls /tmp/lthn-easy/
build  conf  configure.log  env.mk
```
Oh! There we have a configure.log file! It might contain the log from the deploy script run.
Take a look:
```bash
$ cat /tmp/lthn-easy/configure.log
./configure.sh --generate-providerid --with-wallet-address iz49qfAhznd4PjF7LcZMSpWJYzEkoZ1tpP6ULWsZRG2uBBGSyNGKp1xACsriQTBZpMTNQKrmXp6jtKwcaoYoTgQf2giTFYme4 --with-wallet-rpc-pass user --with-wallet-rpc-pass pass --easy --client --server --prefix / --python-bin /usr/bin/python3 --pip-bin /usr/bin/pip3 --runas-user lthn --runas-group lthn
```
OK this is another log. How the configure.sh script was run. Here we also see default username and password used for the lethean-wallet-vpn-rpc so we need to find out where to change this too. Never use default passwords ;-)

I think we should clean this directory because I got the error I need to run the script again. But before doing this we can look around and see what's in there. I found the files "build/etc/provider.private, build/etc/provider.public, build/etc/provider.seed" mentioned in the output from the script inside the directory /tmp/lthn-easy/ so at least it is temporarily stored there. For now it is enough to know it use /tmp/lthn-easy to store stuff during the run of the deploy script.

Let's look further in lthn-easy-deploy-node.sh to see what is happening.
It creates the ca.cfg file that is used when generating certificates.
If variable DAEMON_HOST is empty it starts lethean-daemon service
If the wallet file does not exist it creates a new wallet.

It sets the WALLET variable to the wallet address. So what I said earlier about exporing variables I was probably wrong that WALLET should be replaced with WALLETFILE. Maybe it is not necessary to export WALLETFILE but WALLET is. I Think I can remove that comment above, or just ask Lukas if it should also include WALLETFILE or not. For now just leave things as they are and see what happens.

It creates the file dispatcher.ini.tmpl
It runs the script /usr/lib/lthn/lthn-configure.sh
It creates the /etc/lthn/dispatcher.ini file if it does not exist
If /etc/lthn/dispatcher.ini already exists it displays the error message "dispatcher.ini already exists! Stopping. To continue, remove old /etc/lthn/dispatcher.ini and run again by yourself!"

I got that error message so I need to remove this file!

It removes the file "build/etc/dispatcher.ini", I guess this is in /tmp/lthn/ directory

If the directory /etc/lthn/ca/ exists it stops the script with an error message to clean it manually. I Think this is to avoid certificates being removed by mistake. You should be sure that you really want this.

It deletes the directory /etc/lthn/ca/
It copies everything from /tmp/lthn-easy/build/etc directory to /etc/lthn directory.
Finally it generate sdp.json file and tries to upload it with lvmgmt program.

So now we know a bit what the /usr/bin/lthn-easy-deploy-node.sh script does and where it store files.
It creates files temporary in /tmp/lthn-easy/ directory and subdirectories and then copies files to /etc/lthn directory when finnished. If there is an error it will quit with error message before it copies files to /etc/lthn directory.

So let's take a detailed look in the /etc/lthn directory
```bash
$ ls -al /etc/lthn/
total 84
drwxr-xr-x  2 root root 4096 Jun  4 18:37 .
drwxr-xr-x 75 root root 4096 Jun  5 05:26 ..
-rw-r--r--  1 root root    0 Jun  4 18:37 dispatcher.ini
-rw-r--r--  1 root root  881 Mar 27 19:00 dispatcher.ini.tmpl
-rw-r--r--  1 root root   22 Mar 27 19:00 dst_deny.doms
-rw-r--r--  1 root root   52 Mar 27 19:00 dst_deny.ips
-rw-r--r--  1 root root  155 Mar 27 19:00 ha_credit.http
-rw-r--r--  1 root root  255 Mar 27 19:00 ha_err_badid.http
-rw-r--r--  1 root root  285 Mar 27 19:00 ha_err_connect.http
-rw-r--r--  1 root root  105 Mar 27 19:00 ha_err_generic.http
-rw-r--r--  1 root root  267 Mar 27 19:00 ha_err_nopayment.http
-rw-r--r--  1 root root  273 Mar 27 19:00 ha_err_overlimit.http
-rw-r--r--  1 root root  243 Mar 27 19:00 ha_info.http
-rw-r--r--  1 root root 3049 Mar 27 19:00 haproxy_client.tmpl
-rw-r--r--  1 root root 7003 Mar 27 19:00 haproxy_server.tmpl
-rw-r--r--  1 root root  544 Mar 27 19:00 logging.conf.tmpl
-rw-r--r--  1 root root  839 Mar 27 19:00 openvpn_client.tmpl
-rw-r--r--  1 root root  624 Mar 27 19:00 openvpn_server.tmpl
-rw-r--r--  1 root root   10 Mar 27 19:00 src_allow.ips
-rw-r--r--  1 root root    1 Mar 27 19:00 src_deny.ips
-rw-r--r--  1 root root  341 Mar 27 19:00 stunnel.tmpl

```
All the files created "Mar 27 19:00" must have been installed by the lethean software packages. The only newer file there is the empty dispatcher.ini file which caused my error. There is no ca directory so no certificates have been copied. Only thing needed here to prepare for second run of deploy script is to remove the dispatcher.ini file:
```bash
$ sudo rm /etc/lthn/dispatcher.ini
[sudo] password for lthn:
```

And we can clean the /tmp/lthn-easy directory since the first run failed and we want to try it again from scratch:
```bash
$ sudo rm -rf /tmp/lthn-easy
```

## Run the deploy script (2nd try)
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
The file contains all information needed to get access to the coins in the wallet (the 25 Words for recovery). Please write the 25 Words down at a safe place before deleting this file. Or store the file at a safe place. Also make backup of the generatted wallet.key file (here supereasynode.key) and your wallet password. You also would like to keep the your wallet address. 

## Check that the wallet works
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
The exit node use atormatic control of incoming transactions of LTHN cryptocurrency to the wallet before it accept incoming VPN connections. To programmatically control the wallet we need a wallet version specialized for remote programmatically usage. The lethean-wallet-vpn-rpc service enables an API (Applicaion Programming Interface) that can be used by other software to control the wallet functions programatically.

There is a lethean-wallet-vpn-rpc.service unit file for systemd. This service use settings that are stored in the file /etc/default/lethean-wallet-vpn-rpc. However by some reason the settings entered in the deploy script have not been copied to the default settings file. So we do it manually:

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
In previous versions there have also been a variable telling what RPC port number to use. We can try without setting this variable first and see if it works. We need to change wallet-username and wallet-password to correspond with the settings in /etc/default/lethean-wallet-vpn-rpc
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

I have not seen the endpoint variable before in dispatcher.ini and should it really be set to 127.0.0.1?
Normally endpoint is set in sdp.json file to the public IP or FQDN and port of the exit node. If we get problems we might need to come back and review dispatcher.ini again. I don't feel that this is as it use to have been.

Now is a good time to test if the lethean-wallet-vpn-rpc service can be started without any error. If you use local daemon you should have lethean-daemon running first and wait until vlockchain is fully synced (check the file ~./intensecoin/intensecoin.log if you use local daemon). But here we use the remote node so we don't have to wait for the letheand to sync.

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
First we take a look at the content of the tinyproxy configuration file:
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
It should only allow 127.0.0.1 (this might also be the reason why we can't use localhost in dispatcher.ini and must change to 127.0.0.1 becuase then it might try ipv6 address for localhost).

These lines are alos interesting:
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
We should also allow port 80 for http and port 8443 to make Tradeogre work properly. Speedtest.net use ports 8080 and 5060 to measure speed but port 8080 might be good to not open because it can be abused. You decide but I choose following settings in that section:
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

## Configure the sdp.json file

