### Update CentOS
See also [CentOS-6](Install-NicTool-on-CentOS)
```
yum update
```
### Install Dependencies
On CentOS, especially a minimal install, it's helpful to pre-install a few dependencies.

```
yum -y install mariadb mariadb-server mariadb-devel
systemctl enable mariadb
systemctl start mariadb
systemctl status mariadb

yum -y install httpd httpd-devel mod_ssl epel-release
yum -y install mod_perl mod_perl-devel
systemctl start httpd
systemctl enable httpd
systemctl status httpd

yum -y install curl gcc make gettext gettext-devel rsync libxml2 libxml2-devel
yum -y install perl-Net-IP perl-XML-Parser perl-XML-LibXML perl-Digest-HMAC perl-ExtUtils-MakeMaker perl-App-cpanminus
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
cd client; perl Makefile.PL; make; sudo make install clean
cd ../server; perl Makefile.PL; make; sudo make install clean
```
### Install NicTool perl dependencies
```
yum -y install perl-CPAN perl-Module-Build perl-LWP-Protocol-https
cd /usr/local/nictool/server; perl bin/nt_install_deps.pl
cd /usr/local/nictool/client; perl bin/install_deps.pl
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
vi server/lib/nictoolserver.conf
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
curl -O http://www.nictool.com/download/nictool.conf
vi nictool.conf
mv nictool.conf /etc/httpd/conf.d/z_nictool.conf 
```
restart apache
```
systemctl restart httpd
yum -y install policycoreutils-python
grep httpd /var/log/audit/audit.log | grep denied | audit2allow -M nictool
semodule -i nictool.pp
systemctl restart httpd
```