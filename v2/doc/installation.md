# Lenticularis-S3 Installation Procedure

__THE SERVER HOST SHOULD NOT BE OPEN TO USERS__.  Lens3 does not
protect it from malicious connections inside the server.

## Outline

This document describes initial setting for Lenticularis-S3 (Lens3).
It is what are performed by installing an RPM.  Further settings are
in [setting-guide.md](setting-guide.md).

The steps are:

  - Install Lens3
  - Prepare prerequisite software
  - Start Valkey
  - Start Lens3 service (lenticularis-mux)

## Software Needed

  - Apache-HTTPD 2.4
  - Valkey 7 or 8
  - logrotate 3
  - Golang
  - Git
  - (Mosquitto 2)

## Summary of System Changes

Lens3 consists of a couple of services.  A reverse-proxy can be any
server, but Apache HTTP Server is used in this document.  A keyval-db
server, Valkey, runs at port=6378.  The Lens3 services, Multiplexer
and Registrar, run at port=8003 and port=8004, respectively.  The
proxy is set up to forward requests to Multiplexer and Registrar.

New pseudo user with sudo (a pseudo user for the services)

  - lenticularis:lenticularis (home at /var/lib/lenticularis)
  - /usr/lib/sysusers.d/lenticularis-user.conf
  - /etc/sudoers.d/lenticularis-sudoers

A pseudo user "lenticularis" is the owner of the services in this
document, who is given a privilege of sudoers.  Logs and Valkey-DB are
owned by "lenticularis".

Firewall: services and thier ports

  - HTTP Proxy (port=443,80)
  - Valkey (port=6378)
  - Multiplexer (port=8003)
  - Registrar (port=8004)

Selinux: changes on files and ports

  - /var/log/lenticularis-valkey
  - TCP ports 8003, 8004, 6378

Files and directories

  - /usr/lib/sysusers.d/lenticularis-user.conf
  - /etc/sudoers.d/lenticularis-sudoers
  - /usr/lib/systemd/system/lenticularis-mux.service
  - /usr/lib/systemd/system/lenticularis-valkey.service
  - /etc/lenticularis/lens3.conf
  - /etc/lenticularis/valkey.conf
  - /var/lib/lenticularis/
  - /var/log/lenticularis/
  - /var/log/lenticularis-valkey/
  - /usr/local/bin/
  - /etc/httpd/ or /etc/apache/
  - /run/lenticularis-valkey/ (temporary)

## Build and Install Lens3

Note "$TOP" in the following refers to the top directory in the
downloaded Lens3 package.

Build and install Lens3.  Copy the binary files ("lenticularis-mux"
and "lenticularis-admin") to "/usr/local/bin".

```
cd $TOP/v2/
make get
make build
# sudo -s
install -m 755 -c $TOP/v2/cmd/lenticularis-mux/lenticularis-mux /usr/local/bin/
install -m 755 -c $TOP/v2/cmd/lenticularis-admin/lenticularis-admin /usr/local/bin/
```

Lens3 needs "s3-baby-server".  Install its binary in "/usr/local/bin".
"s3-baby-server" is a small AWS-S3 server, which is a separate
software and can be found in github.com:

  - https://github.com/RIKEN-RCCS/s3-baby-server

## Prerequisites

Installing software packages is highly distro-dependent.  See the
specific page.

  - [prep-rocky.md](prep-rocky.md)
  - [prep-ubuntu.md](prep-ubuntu.md)

## Make Pseudo User

Make a pseudo user "lenticularis" for the services.  Most of the
operation and installation are performed as a user "lenticularis".

Using systemd-sysusers, copy
"$TOP/v2/unit-file/lenticularis-user.conf" to "/usr/lib/sysusers.d/",
and run "systemd-sysusers".  Also create the home of "lenticularis" as
"/var/lib/lenticularis".

```
cp $TOP/v2/unit-file/lenticularis-user.conf /usr/lib/sysusers.d/
systemd-sysusers
mkdir /var/lib/lenticularis
chown lenticularis:lenticularis /var/lib/lenticularis
chmod 755 /var/lib/lenticularis
```

Or, create a user manaully.  Her UID/GID will be selected from the
lower range below 1000 that won't conflict with real users.  Fix her
umask appropriately such as by `umask 022`.

```
useradd -K UID_MIN=301 -K UID_MAX=499 -K GID_MIN=301 -K GID_MAX=499 -U -d /var/lib/lenticularis lenticularis
```

## Start Valkey

Lens3 uses a separate Valkey instance running at port=6378 (not
well-known port=6379).

Prepare a configuration file as "/etc/lenticularis/valkey.conf".
Change the owner and edit the "requirepass" field.  __KEEP IT
SECURE__, because it includes a password.  Starting Valkey will fail
when the owner of /etc/lenticularis/valkey.conf is not "lenticularis".
The "requirepass" field needs be changed from the sample file.

Some of the fields:

  - "bind": Network interfaces; localhost by default
  - "port": A port for Valkey
  - "requirepass": A passhprase for Valkey

```
mkdir /etc/lenticularis
cp $TOP/v2/unit-file/valkey.conf /etc/lenticularis/valkey.conf
chown lenticularis:lenticularis /etc/lenticularis/valkey.conf
chmod 660 /etc/lenticularis/valkey.conf
vi /etc/lenticularis/valkey.conf
```

Prepare a systemd unit file for Valkey, and start/restart Valkey.

```
cp $TOP/v2/unit-file/lenticularis-valkey.service /usr/lib/systemd/system/
systemctl daemon-reload
systemctl enable lenticularis-valkey
systemctl start lenticularis-valkey
```

Multiplexer and Registrar connect to Valkey using the information held
in "/etc/lenticularis/lens3.conf".  Copy and edit the configuration
file.  Set the Valkey's password in it.  __KEEP IT SECURE ALL THE TIME__.
Note that Lens3 stores everything in Valkey, including S3 access keys
which are stored in plain text.

```
cp $TOP/v2/unit-file/lens3.conf /etc/lenticularis/lens3.conf
chown lenticularis:lenticularis /etc/lenticularis/lens3.conf
chmod 660 /etc/lenticularis/lens3.conf
vi /etc/lenticularis/lens3.conf
```

## Store Lens3 Settings in Keyval-DB

Multiplexer and Registrar load the configuration from the keyval-db
(Valkey).  This section prepares it.  It is better to run
`lenticularis-admin` on the same host running the keyval-db.  See the
following description of the fields of the configurations.

  - [configuration.md](configuration.md)

Make the configurations in files to load them in the keyval-db.

```
# su - lenticularis
cd ~lenticularis
cp $TOP/v2/unit-file/mux-default.conf /var/lib/lenticularis/mux.conf
cp $TOP/v2/unit-file/reg-default.conf /var/lib/lenticularis/reg.conf
vi mux.conf
vi reg.conf
```

Load the Lens3 configuration from the files.  Note
`lenticularis-admin` needs "lens3.conf" containing connection
information to the keyval-db.  Keep "lens3.conf" secure, when it is
necessary to copy it.

```
cp /etc/lenticularis/lens3.conf /var/lib/lenticularis/lens3.conf
chown lenticularis:lenticularis /var/lib/lenticularis/lens3.conf
chmod 660 /var/lib/lenticularis/lens3.conf
# su - lenticularis
lenticularis-admin -c ./lens3.conf load-conf /var/lib/lenticularis/mux.conf
lenticularis-admin -c ./lens3.conf load-conf /var/lib/lenticularis/reg.conf
lenticularis-admin -c ./lens3.conf show-conf
```

Check the syntax of json before loading the configuration.  It can be
checked by tools such as "jq".  "jq" is a command-line JSON processor.

```
cat mux.conf | jq
cat reg.conf | jq
```

We do not start the service, lenticularis-mux, yet.  Note that
restarting the service is needed after changing the configuration.
It is by `systemctl restart lenticularis-mux`.

## Set up sudoers for Multiplexer

Lens3 runs an S3 backend server as a non-root process, and it uses
sudo for it.  Copy and edit an entry in
"/etc/sudoers.d/lenticularis-sudoers".  The provided example setting
is that the user "lenticularis" is only allowed to run
"/usr/local/bin/s3-baby-server" via sudo.

```
cp $TOP/v2/unit-file/lenticularis-sudoers /etc/sudoers.d/
vi /etc/sudoers.d/lenticularis-sudoers
chmod 440 /etc/sudoers.d/lenticularis-sudoers
```

## Start Multiplexer and Registrar Services

Multiplexer and Registrar are two threads in a single binary.  They
will be started as a system service as "lenticularis-mux".  Copy the
systemd unit file for the service.  It is started with the user
"lenticularis" (UID:GID=lenticularis:lenticularis).

```
cp $TOP/v2/unit-file/lenticularis-mux.service /usr/lib/systemd/system/
```

```
systemctl daemon-reload
systemctl enable lenticularis-mux
systemctl start lenticularis-mux
systemctl status lenticularis-mux
```

## Check the Status

Proxy status:

```
systemctl status http
Or,
systemctl status apache2
Or,
systemctl status nginx
```

Valkey status:

```
systemctl status lenticularis-valkey
```

Lenticularis status:

```
systemctl status lenticularis-mux
su - lenticularis
cd ~lenticularis
lenticularis-admin -c ./lens3.conf show-mux
```

The admin command `show-mux` shows the endpoints of Multiplexers.
Something goes wrong if it were empty.
