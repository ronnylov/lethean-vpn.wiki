I had some issues on OVH VPS which use something called cloud-config to setup debian Linux. So it behaves a bit different than a standard debian Linux installation. This article describes how I made workarounds for these issues. The issues arised when I was trying the ["Full Lethean exit node install guide"](https://github.com/ronnylov/lethean-vpn/wiki/Full-Lethean-exit-node-install-guide).

### Change the host name (optional)
This issue arised [here](https://github.com/ronnylov/lethean-vpn/wiki/Full-Lethean-exit-node-install-guide#change-the-host-name-optional).

There is an article describing hos to do this [here](https://docs.ovh.com/gb/en/public-cloud/changing_the_hostname_of_an_instance/).

You can use nano instead of vim as editor if you prefer that:
```bash
$ sudo nano /etc/cloud/cloud.cfg
```
See the [article](https://docs.ovh.com/gb/en/public-cloud/changing_the_hostname_of_an_instance/) above how to edit the files.


https://github.com/ronnylov/lethean-vpn/wiki/Full-Lethean-exit-node-install-guide#setting-up-firewall-with-iptables