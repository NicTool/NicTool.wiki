### Update CentOS

First step is to update the system to the latest and greatest version of CentOS

```
yum update
```

When installing NicTool on CentOS, especially a minimal install, it's necessary to manually install a few dependencies first.

    yum install mysql mysql-server mysql-devel
    chkconfig mysqld on
    service mysqld start

    yum install httpd httpd-devel mod_perl mod_perl-devel mod_ssl 
    chkconfig httpd on
    service httpd start

    yum install curl gcc make gettext gettext-devel rsync libxml2 libxml2-devel
    yum install perl-Net-IP perl-XML-Parser perl-XML-LibXML perl-Digest-HMAC


# Install NicTool Server & Client

    mkdir /usr/local/nictool && cd /usr/local/nictool
    tar -xzf ~/NicTool.tar.gz
    tar -xzf server/NicToolServer-2.??.tar.gz
    tar -xzf client/NicToolClient-2.??.tar.gz
    mv server foo; mv NicToolServer-2.?? server
    mv client bar; mv NicToolClient-2.?? client
    rm -rf foo bar
    cd client; perl Makefile.PL; make; sudo make install clean
    cd ../server; perl Makefile.PL; make; sudo make install clean

# Install NicTool dependencies

    cd /usr/local/nictool/server; perl bin/nt_install_deps.pl
    cd /usr/local/nictool/client; perl bin/install_deps.pl

# Install NicTool database

    cd /usr/local/nictool/server/sql
    perl create_tables.pl

# configure nictoolserver.conf

Make sure the database settings are the same as what you defined in create_tables.pl

    vi /usr/local/nictool/server/lib/nictoolserver.conf

# configure apache

## install a self-signed SSL certificate

    mkdir /etc/ssl/certs /etc/ssl/private
    chmod o-r /etc/ssl/private
    openssl req -x509 -nodes -days 2190 -newkey rsa:2048 -keyout /etc/ssl/private/server.key -out /etc/ssl/certs/server.crt

## install nictool Apache vhost declarations

    fetch -o /etc/httpd/conf.d/z_nictool.conf  http://www.nictool.com/download/nictool.conf

## adjust httpd.conf

    vim /etc/httpd/conf.d/z_nictool.conf

## restart apache

    service httpd restart