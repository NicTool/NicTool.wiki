## Install Dependencies

    pkg install -y perl5 mysql55-server apache24 rsync

## Install NicTool Server & Client

Download the latest version of NicTool from the [tnpi.net store](https://www.tnpi.net) and copy it to your home directory on the server. Then:

    mkdir -p /usr/local/nictool
    cd /usr/local/nictool
    tar -xzf $HOME/NicTool.tar.gz
    tar -xzf server/NicToolServer-2.??.tar.gz
    tar -xzf client/NicToolClient-2.??.tar.gz
    rm -rf client server
    mv NicToolServer-2.?? server
    mv NicToolClient-2.?? client
    cd client; perl Makefile.PL; make; sudo make install clean
    test -f lib/nictoolclient.conf || cp lib/nictoolclient.conf.dist lib/nictoolclient.conf
    cd ../server; perl Makefile.PL; make; sudo make install clean

### Install perl dependencies

    cd /usr/local/nictool/server; perl bin/nt_install_deps.pl
    cd /usr/local/nictool/client; perl bin/install_deps.pl

## Configure MySQL

    echo 'mysql_enable="YES"' >> /etc/rc.conf
    service mysql-server start
    cd /usr/local/nictool/server/sql
    perl create_tables.pl

## configure nictoolserver.conf

Make sure the database settings are the same as what you defined in create_tables.pl

    cd /usr/local/nictool/server/lib
    test -f nictoolserver.conf || cp nictoolserver.conf.dist nictoolserver.conf
    $EDITOR nictoolserver.conf

## configure apache

### install a self-signed SSL certificate

    mkdir /etc/ssl/certs /etc/ssl/private
    chmod o-r /etc/ssl/private
    openssl req -x509 -nodes -days 2190 -newkey rsa:2048 -keyout /etc/ssl/private/server.key -out /etc/ssl/certs/server.crt

## install nictool Apache vhost declarations

    fetch -o /usr/local/etc/apache24/Includes/nictool.conf \
        http://www.nictool.com/download/nictool-24.conf

## adjust httpd.conf

Enable perl_module, mod_ssl, and set ServerName.

    $EDITOR /usr/local/etc/apache24/httpd.conf

## start apache

    echo 'apache24_enable="YES"' >> /etc/rc.conf
    service apache24 start

Point your web browser at https://my.nictool.host/