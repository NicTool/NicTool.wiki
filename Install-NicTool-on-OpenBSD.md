Tested on OpenBSD 5.5

### install packaged dependencies

    export PKG_PATH=ftp://mirror.esc7.net/pub/OpenBSD/5.5/packages/`machine -a`/
    pkg_add -r ap2-mod_perl-2.0.7p0.tgz
    pkg_add -r mysql-server

$EDITOR /etc/apache2/httpd2.conf and add the following line:

    LoadModule perl_module /usr/local/lib/apache2/mod_perl.so

### Install NicTool Server & Client

    cd /var/www/htdocs
    mkdir nictool
    tar -xzf /home/matt/NicTool.tar.gz
    tar -xzf client/NicToolClient-2.24.tar.gz
    tar -xzf server/NicToolServer-2.24.tar.gz
    rm -rf client server
    mv NicToolServer-2.24 nictool/server
    mv NicToolClient-2.24 nictool/client
    cd nictool/server
    ./bin/nt_install_deps.pl


    apachectl start