# Prerequisite on Debian/Ubuntu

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

## Log File Directories

Create directories for logging.

```
mkdir /var/log/lenticularis
chown lenticularis:lenticularis /var/log/lenticularis
chmod 700 /var/log/lenticularis

mkdir /var/log/lenticularis-valkey
chown lenticularis:lenticularis /var/log/lenticularis-valkey
chmod 700 /var/log/lenticularis-valkey
```

## Firewall Setting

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

## Proxy Setting, using Apache-HTTPD

Prepare a configuration file in "/etc/apache2/conf-available/".

Choose a template "lenticularis-proxy-basic.conf" or
"lenticularis-proxy-oidc.conf" in $TOP/v2/proxy-apache/, and edit it.

```
cd /etc/apache2/conf-available/

cp $TOP/v2/proxy-apache/lenticularis-proxy-basic.conf ./
chown root:root lenticularis-proxy-basic.conf
chmod 640 lenticularis-proxy-basic.conf

vi lenticularis-proxy-basic.conf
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

Start httpd.

```
systemctl reload apache2
systemctl enable apache2
systemctl restart apache2
```

### Note on Proxy Setting

A trailing slash in ProxyPass/ProxyPassReverse lines is necessary (in
both the pattern part and the URL part as noted in Apache-HTTPD
documents).  It instructs the proxy to forward directory accesses to
Registrar.  As a consequence, accesses by
"https://lens3.exmaple.com/lens3.sts" (without a slash) will fail.

```
ProxyPass /lens3.sts/ http://localhost:8004/
ProxyPassReverse /lens3.sts/ http://localhost:8004/
```

### Host Certificate (Tips)

To add a cert for https, copy the certificate files and edit the
configuration file.  Settings are in
"/etc/apache2/sites-available/default-ssl.conf".  Lines should look
like the following.

```
cp lens3.pem /etc/ssl/certs/lens3.pem
cp lens3.key /etc/ssl/private/lens3.key
chown root:ssl-cert /etc/ssl/private/lens3.key
chmod 640 /etc/ssl/private/lens3.key

cd /etc/apache2/sites-available/
vi default-ssl.conf

SSLEngine on
SSLCertificateFile      /etc/ssl/certs/lens3.pem
SSLCertificateKeyFile   /etc/ssl/private/lens3.key
#SSLCertificateChainFile /etc/apache2/ssl.crt/server-ca.crt
```

Then, eable them and restart httpd.

```
a2enmod ssl
a2ensite default-ssl

a2query -c
a2query -m

systemctl reload apache2
systemctl restart apache2
```

### OIDC Setting (Tips)

Install the OIDC module.  Its package name is
"libapache2-mod-auth-openidc".  Installing it enables "auth_openidc"
configuration by default, so disable it though its defintion is empty.

```
a2disconf auth_openidc
systemctl reload apache2
```

Copy a template file for OIDC, edit it, and then enable it.

```
cd /etc/apache2/conf-available
cp $TOP/v2/proxy-apache/lenticularis-proxy-oidc.conf ./
chown root:root lenticularis-proxy-oidc.conf
chmod 640 lenticularis-proxy-oidc.conf
vi lenticularis-proxy-oidc.conf

a2enconf lenticularis-proxy-oidc.conf

a2query -c
a2query -m

systemctl reload apache2
systemctl restart apache2
```
