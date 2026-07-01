# Prerequisite Software Installation on Redhat/Rocky

This document assumes Rocky 10.1 (in Mar 2026).

## Package Installation

In earlier releases of Rocky Linux, Valkey may be in EPEL.  Then, add
EPEL to the repository list.

```
dnf install epel-release
dnf repolist
```

Install software packages, incluing Apache-HTTPD with OpenID Connect
(optional).

```
dnf install httpd mod_ssl mod_proxy_html
dnf install mod_auth_openidc
dnf install valkey
dnf install logrotate
```

Optionally, install basic tools to build Lens3 binaries from the
source.  Some tests in Lens3 use Python.

```
dnf groupinstall "Development Tools"
dnf install golang
dnf install rpm-devel
```

## Prepare Log File Directories

Valkey uses Redis's selinux settings.

Create directories for logging, and modify their security attributes.
Valkey requires "redis_log_t" to write its logs, and logrotate
requires "var_log_t" or "redis_log_t".  Note "tmp_t"-type won't work
due to the policy for logrotate.  Enforce the attribute by restorecon
(or using "chcon -t redis_log_t").

```
mkdir /var/log/lenticularis
chown lenticularis:lenticularis /var/log/lenticularis
chmod 700 /var/log/lenticularis
ls -dlZ /var/log/lenticularis
(* Check the context is with var_log_t on /var/log/lenticularis. *)

mkdir /var/log/lenticularis-valkey
chown lenticularis:lenticularis /var/log/lenticularis-valkey
chmod 700 /var/log/lenticularis-valkey
semanage fcontext -a -t redis_log_t "/var/log/lenticularis-valkey(/.*)?"
semanage fcontext -l | grep lenticularis-valkey
restorecon -r -v /var/log/lenticularis-valkey
ls -dlZ /var/log/lenticularis-valkey
(* Check the context is with redis_log_t on /var/log/lenticularis-valkey. *)
```

## Enable HTTP Connections

Let SELinux accept connections inside a local host.

```
semanage port -a -t http_port_t -p tcp 8003
semanage port -a -t http_port_t -p tcp 8004
semanage port -a -t redis_port_t -p tcp 6378
semanage port --list
setsebool -P httpd_can_network_connect 1
```

Modify the firewall setting to accept connections to port=443 and
port=80.

```
firewall-cmd --state
firewall-cmd --list-all
firewall-cmd --zone=public --add-port=443/tcp --add-port=80/tcp --permanent
firewall-cmd --reload
```

## Setting Apache-HTTPD and Start the Service

Prepare a configuration file in "/etc/httpd/conf.d/".  

Choose a template "lenticularis-proxy-basic.conf" or
"lenticularis-proxy-oidc.conf" in $TOP/v2/proxy-apache/.  Copy one as
"lenticularis-proxy.conf" and edit it.

Note running "restorecon" sets the "system_u"-user on the file (or,
you may run "chcon -u system_u" on the file).

```
cp $TOP/v2/proxy-apache/lenticularis-proxy-basic.conf /etc/httpd/conf.d/lenticularis-proxy.conf
chown root:root /etc/httpd/conf.d/lenticularis-proxy.conf
chmod 640 /etc/httpd/conf.d/lenticularis-proxy.conf
vi /etc/httpd/conf.d/lenticularis-proxy.conf
restorecon -v /etc/httpd/conf.d/lenticularis-proxy.conf
ls -lZ /etc/httpd/conf.d/lenticularis-proxy.conf
(* Check the context is with system_u on it. *)
```

Restart httpd.

```
systemctl restart httpd
```
