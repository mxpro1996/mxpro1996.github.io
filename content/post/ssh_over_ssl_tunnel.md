---
title: "使用SSL_TCP通过禁止ssh进出的局域网"
date: 2024-10-10T20:36:24+08:00
draft: false
slug: "1010"
categories: ["编程与工具"]
tags: ["Linux", "工具"]
---

```bash
# How to tunnel SSH over SSL/TLS

laptop ssh -> laptop stunnel -> evil network -> internet -> your server -> your server ssh

## Server (your shell server/home box/work box/whatever)

Sets up a stunnel process listening externally on port 2443/tcp, forwards to localhost 22/tcp

- Install stunnel, e.g.  `yum install stunnel`
- Install server config snippet to `/etc/stunnel/stunnel.conf`
- Create a TLS cert+key pair, save to `/etc/stunnel/stunnel.pem`

Quick and dirty self signed cert, if you don't care about repudiation:
`openssl req -new -x509 -days 365 -nodes -out stunnel.pem -keyout stunnel.pem`

- Create the chroot directory: `mkdir /var/run/stunnel ; chown nobody.nobody /var/run/stunnel`
- Run the server:  `stunnel /etc/stunnel/stunnel.conf`  if there isn't an init script
- Remember to open iptables to accept connections on 2443/tcp if you use it!

## Client/laptop

Sets up a stunnel process listening on the laptop on port 2443

- Install stunnel
- Install client config to your homedir as stunnel-client.conf
- Edit `connect=` line to change to the name/address of your server, e.g. `connect=myserver.example.com:2443`
- Run the client:  `stunnel stunnel-client.conf`

## Testing/verification
Testing ssh:
lapdance:~ bwann$ ssh -p 2443 localhost uname -n
my-server.wann.net
## Usage

On your laptop, ssh to localhost port 443.  This will connect you to the sshd running on your server. Done!

ssh -p 4443 localhost`
```

```bash
cert = /etc/stunnel/stunnel.pem
sslVersion = TLSv1
options = NO_SSLv2
options = NO_SSLv3
chroot = /var/run/stunnel
setuid = nobody
setgid = nobody
pid = /stunnel.pid
socket = l:TCP_NODELAY=1
socket = r:TCP_NODELAY=1

[sshd]
accept = 2443
connect = 22
TIMEOUTclose = 0
```


```bash
pid = /tmp/stunnel.pid
client=yes
[ssh]
accept=2443
connect=my-server.wann.net:2443
```
