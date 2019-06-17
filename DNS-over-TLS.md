Wikipedia [describes](https://en.wikipedia.org/wiki/DNS_over_TLS) DNS over TLS like this:

> DNS over TLS (DoT) is a security protocol for encrypting and wrapping Domain Name System (DNS) queries and answers via the Transport Layer Security (TLS) protocol. The goal of the method is to increase user privacy and security by preventing eavesdropping and manipulation of DNS data via man-in-the-middle attacks. 

Normally DNS queries and answers are not encrypted which makes it possible for ISP, goverments or other people that want to spy to do man-in-the middle attacks, for instance replace or block answers from DNS servers. By using protocols with encryption it becomes much harder to do this. DNS over TLS is one way to do it. DNS over HTTPS is another way.

[Stubby](https://dnsprivacy.org/wiki/display/DP/DNS+Privacy+Daemon+-+Stubby) is an application that acts as a local DNS Privacy stub resolver (using DNS-over-TLS). Stubby encrypts DNS queries sent from a client machine (desktop or laptop) to a DNS Privacy resolver increasing end user privacy.

[Unbound](https://nlnetlabs.nl/projects/unbound/about/) is a validating, recursive, caching DNS resolver. It is designed to be fast and lean and incorporates modern features based on open standards.

We are going to use Stubby in combination with Unbound - Unbound provides a local cache and Stubby manages the upstream TLS connections (since Unbound cannot yet re-use TCP/TLS connections). You can get the same result by combining Stubby with dnsmasq as described [here](https://stafwag.github.io/blog/blog/2018/09/09/dns-privacy-with-stubby-part1-gnulinux/).

Installing Stubby on debian involves compiling from source code and may be a bit complicated for normal users. Combining it with Unbound also involves some configuration. A much easier way to do it is to use precompiled docker images. Matthew Vance has developed [a docker solution that sets this configuration up](https://github.com/MatthewVance/stubby-docker). You can find them on dockerhub too - [Stubby](https://hub.docker.com/r/mvance/stubby) and [Unbound](https://hub.docker.com/r/mvance/unbound).

> This allows you to run a Stubby for better DNS over TLS support than Unbound provides without losing the performance benefits of having a local caching DNS resolver.

## Install Docker and Docker Compose
You need docker and docker-compose to follow this guide. If you have not already installed it you can take a look at our [Docker and Docker Compose](https://github.com/ronnylov/lethean-vpn/wiki/Docker-and-Docker-Compose) guide.

## Install stubby-docker
First we create the directory structure. I make a hidden directory .docker-compose with sub-directory dns and then switch to this directory:
```bash
$ mkdir -p .docker-compose/dns
$ cd .docker-compose/dns
```
If you don't already have git installed you must install it:
```bash
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install git
```
Now we clone the github repository for stubby-docker. It will download the files from github.
```bash
$ git clone https://github.com/MatthewVance/stubby-docker.git
```
It should have created a sub-directory stubby-docker. So whe change to this directory and take a look.
```bash
$ cd stubby-docker
$ ls
docker-compose.yml  LICENSE  README.md  stubby  unbound
```
So the files are there. Let's look at [README](https://github.com/MatthewVance/stubby-docker/blob/master/README.md)
It say:

Run these containers with the following command:
```bash
docker-compose up -d
```
Next, point your DNS to the IP of your Docker host running the Unbound container.

```