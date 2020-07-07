### Update Ubuntu 18.04

```
apt-get update
apt-get upgrade
```

### Install Dependencies
On Ubuntu Server, it helps to pre-install a few dependencies.

```
apt-get install -y mysql-client mysql-server libdbi-perl libdbix-simple-perl libdbd-mysql-perl
apt-get install -y apache2 libapache2-mod-perl2 libapache2-mod-perl2-dev libapache-dbi-perl

apt-get install -y curl gcc make gettext rsync libxml2 git cpanminus
apt-get install -y libnet-ip-perl libxml-parser-perl libxml-libxml-perl libdigest-hmac-perl
apt-get install -y libjson-perl librpc-xml-perl libsoap-lite-perl

apt-get -y install libmodule-build-perl libmime-base32-perl libmime-base64-perl libbind-confparser-perl
apt-get -y install libssl-dev libcrypt-openssl-rsa-perl libcrypt-openssl-dsa-perl
apt-get -y install libshell-perl libnet-dns-perl libyaml-perl bind9utils
apt-get -y install libwww-perl liburi-perl libmime-tools-perl libmailtools-perl libfile-sharedir-perl libcgi-pm-perl
apt-get -y install libtest-pod-perl libtest-output-perl libperl-prereqscanner-perl 
```

### Install NicTool Server & Client
```
mkdir /usr/local/nictool && cd /usr/local/nictool
tar -xzf ~/NicTool.tar.gz
tar -xzf server/NicToolServer-2.??.tar.gz
tar -xzf client/NicToolClient-2.??.tar.gz
mv server foo; mv NicToolServer-2.?? server
mv client bar; mv NicToolClient-2.?? client
rm -rf foo bar
cd client; perl bin/install_deps.pl; perl Makefile.PL; make; sudo make install clean
cd ../server; perl bin/nt_install_deps.pl; perl Makefile.PL; make; sudo make install clean
```

### Install NicTool database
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
mkdir /etc/ssl/certs /etc/ssl/private
chmod o-r /etc/ssl/private
openssl req -x509 -nodes -days 2190 -newkey rsa:2048 -keyout /etc/ssl/private/server.key -out /etc/ssl/certs/server.crt
```
Install nictool Apache vhost declarations
```
wget http://www.nictool.com/download/nictool.conf
vim nictool.conf
mv nictool.conf /etc/apache2/sites-enabled/
```
restart apache
```
rm /etc/apache2/sites-enabled/000-default.conf
sudo a2enmod ssl
service apache2 restart
```