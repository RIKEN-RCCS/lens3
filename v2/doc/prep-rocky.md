# Prerequisite on Redhat/Rocky

This document assumes Rocky 10.1 (in Mar 2026).

## Package Installation

In releases of Rocky Linux, Valkey may be in EPEL.  Add EPEL to the
repository list if necessary.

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

## Log File Directories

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

## Firewall Setting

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

## Proxy Setting, using Apache-HTTPD

Prepare a configuration file in "/etc/httpd/conf.d/".  Choose a
template "lenticularis-proxy-basic.conf" or
"lenticularis-proxy-oidc.conf" in $TOP/v2/proxy-apache/.  Copy one in
"/etc/httpd/conf.d/" and edit it.

Running "restorecon" sets the "system_u"-user on the file (or,
you may run "chcon -u system_u" on the file).

```
cd /etc/httpd/conf.d
cp $TOP/v2/proxy-apache/lenticularis-proxy-basic.conf ./
chown root:root lenticularis-proxy-basic.conf
chmod 640 lenticularis-proxy-basic.conf
restorecon -v lenticularis-proxy-basic.conf
ls -lZ lenticularis-proxy-basic.conf
(* Check the context is with system_u on it. *)

vi lenticularis-proxy-basic.conf
```

Restart httpd.

```
systemctl restart httpd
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

To add a cert for Apache-HTTPD, copy the cert and edit the
configuration file.  Change the lines of cert and key in
"/etc/httpd/conf.d/ssl.conf".

```
cp lens3.crt /etc/pki/tls/certs/lens3.crt
cp lens3.key /etc/pki/tls/private/lens3.key
chown root:root /etc/pki/tls/private/lens3.key
chmod 600 /etc/pki/tls/private/lens3.key

cd /etc/httpd/conf.d/
vi ssl.conf

+SSLCertificateFile /etc/pki/tls/certs/lens3.crt
+SSLCertificateKeyFile /etc/pki/tls/private/lens3.key
```

### OIDC Authentication (Tips)

For OIDC (OpenID Connect) authentication, there is a good tutorial for
setting Apache-HTTPD with Keyclock -- "3. Configure OnDemand to authenticate
with Keycloak".  See below.

[https://osc.github.io/ood-documentation/.../install_mod_auth_openidc.html](https://osc.github.io/ood-documentation/latest/authentication/tutorial-oidc-keycloak-rhel7/install_mod_auth_openidc.html)

OIDC logging messages are generated in "ssl_error_log".  Verbosity can
be increased by setting "LogLevel" to "debug" in the "<Location
/lens3.sts>" section.  The "LoadModule" line in the sample file
"lenticularis-proxy-oidc.conf" may be redundant, and it generates a
warning message.

```
cd /etc/httpd/conf.d
cp $TOP/v2/proxy-apache/lenticularis-proxy-oidc.conf ./
chown root:root lenticularis-proxy-oidc.conf
chmod 640 lenticularis-proxy-oidc.conf
restorecon -v lenticularis-proxy-oidc.conf
ls -lZ lenticularis-proxy-oidc.conf
(* Check the context is with system_u on it. *)

vi lenticularis-proxy-oidc.conf
```
Restart Apache-HTTPD.

```
systemctl restart httpd
```

### Basic Authentication (Tips)

Prepare passwords for basic authentication.

```
mkdir /etc/httpd/passwd
chown apache:apache /etc/httpd/passwd
chmod 770 /etc/httpd/passwd
touch /etc/httpd/passwd/passwords
chown apache:apache /etc/httpd/passwd/passwords
chmod 660 /etc/httpd/passwd/passwords
htpasswd -b /etc/httpd/passwd/passwords user pass
......
```
