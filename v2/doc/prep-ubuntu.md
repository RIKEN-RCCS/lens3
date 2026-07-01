# Prerequisite Software Installation on Debian/Ubuntu

This document assumes Ubuntu 24.04 (in July 2026).

## Package Installation

Install software packages, incluing Apache-HTTPD with mod_ssl,
mod_proxy, and OpenID Connect (optional).

```
apt install apache2 libapache2-mod-auth-openidc
apt install valkey-server
apt install logrotate
apt install iptables ufw
```

## Prepare Log File Directories

Create directories for logging.

```
mkdir /var/log/lenticularis
chown lenticularis:lenticularis /var/log/lenticularis
chmod 700 /var/log/lenticularis

mkdir /var/log/lenticularis-valkey
chown lenticularis:lenticularis /var/log/lenticularis-valkey
chmod 700 /var/log/lenticularis-valkey
```

## Enable HTTP Connections

Modify the firewall setting to accept connections to port=443 and
port=80.

```
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow proto tcp from 192.168.0.0/24 to any port 22
ufw show added
ufw enable
ufw status verbose
iptables -L
```

## Setting Apache-HTTPD and Start the Service

Prepare a configuration file in "/etc/apache2/conf-available/".

Choose a template "lenticularis-proxy-basic.conf" or
"lenticularis-proxy-oidc.conf" in $TOP/v2/proxy-apache/.  Copy one as
"lenticularis-proxy.conf" and edit it.

```
cp $TOP/v2/proxy-apache/lenticularis-proxy-basic.conf /etc/apache2/conf-available/
chown root:root /etc/apache2/conf-available/lenticularis-proxy-basic.conf
chmod 640 /etc/apache2/conf-available/lenticularis-proxy-basic.conf
vi /etc/apache2/conf-available/lenticularis-proxy-basic.conf
```

Then, enable necessary modules.  Note the module "headers" is needed
for the "RequestHeader" directive, "proxy_http" for
"ProxyPreserveHost".  "a2query" command returns a list of enabled
modules and configurations.

```
a2enmod ssl
a2enmod proxy_http
a2enmod headers
a2enconf lenticularis-proxy-basic.conf

a2query -c
a2query -m
```

Restart httpd.

```
systemctl restart apache2
```
