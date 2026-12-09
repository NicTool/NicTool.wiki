### Update Ubuntu 26.04

```
apt update
apt full-upgrade
```

### Install Dependencies
On Ubuntu Server, it helps to pre-install a few dependencies.

```
apt install -y mysql-client mysql-server libdbi-perl libdbix-simple-perl libdbd-mysql-perl \
    apache2 libapache2-mod-perl2 libapache2-mod-perl2-dev libapache-dbi-perl \
    curl build-essential libcrypt-dev gettext rsync git cpanminus \
    libnet-ip-perl libxml-parser-perl libxml-libxml-perl libdigest-hmac-perl \
    libjson-perl librpc-xml-perl libsoap-lite-perl \
    libmodule-build-perl libmime-base32-perl libbind-confparser-perl \
    libssl-dev libcryptx-perl libcrypt-openssl-rsa-perl libcrypt-openssl-dsa-perl \
    libshell-perl libnet-dns-perl libyaml-perl bind9-utils \
    libwww-perl liburi-perl libmime-tools-perl libmailtools-perl libfile-sharedir-perl \
    libcgi-pm-perl libtest-pod-perl libtest-output-perl libperl-prereqscanner-perl
```

If apt reports a package as unavailable, drop it from the list. The `install_deps` scripts below will install it from CPAN instead.

### Install NicTool Server & Client
```
git clone --depth=1 https://github.com/nictool/NicTool.git /usr/local/nictool
cd /usr/local/nictool/client && perl bin/install_deps.pl && perl Makefile.PL && make && make install clean
cd /usr/local/nictool/server && perl bin/nt_install_deps.pl && perl Makefile.PL && make && make install clean
```

### Install NicTool database
Ubuntu's MySQL 8.4 authenticates the MySQL `root` user through the Unix socket, not a password. Run this as the system root user, and leave the MySQL root password blank when prompted.
```
cd /usr/local/nictool/server/sql
perl create_tables.pl
```

### configure nictoolserver.conf

Make sure the database settings are the same as what you defined in create_tables.pl
```
cd /usr/local/nictool/
cp client/lib/nictoolclient.conf.dist client/lib/nictoolclient.conf
cp server/lib/nictoolserver.conf.dist server/lib/nictoolserver.conf
vim server/lib/nictoolserver.conf
```

### configure apache
Install a self-signed SSL certificate
```
openssl req -x509 -nodes -days 2190 -newkey rsa:2048 \
    -keyout /etc/ssl/private/server.key -out /etc/ssl/certs/server.crt
chmod 600 /etc/ssl/private/server.key
```
Install nictool Apache vhost declarations
```
curl -o /etc/apache2/sites-available/nictool.conf https://www.nictool.com/download/nictool.conf
vim /etc/apache2/sites-available/nictool.conf
```
Enable the site and restart apache
```
a2dissite 000-default
a2ensite nictool
a2enmod ssl
a2dismod mpm_event
a2enmod mpm_prefork
apachectl configtest && systemctl restart apache2
```