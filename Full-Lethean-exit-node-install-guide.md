To follow this guide you need basic knowledge how to use Linux by command line interface. We are using a fresh installed debian 9 64-bit Linux installation. You can rent a VPS online and remotely control it over ssh. If you are a windows user you can use [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

## Create user and group
When you first login on a debian server you login as root user. You must create a normal user that is a member of the lthn group. Easiest way to do this is to name the user lthn.

```bash
# useradd -m lthn
```
Then you must give the user a pasword:
```bash
# passwd lthn
```
Store this password in a safe place and don't loose it. Yo will need it to login to your server.

If your user have a different name you can create the group lthn and add this user to the lthn group. Let's say if we created an user named vpnuser (instead of lthn above) then following steps would have been needed. This is only needed if your user have other name than lthn.

```bash
# groupadd lthn
# gpasswd -a vpnuser lthn
```

