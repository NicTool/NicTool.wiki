The follow provides step by step instructions for installing NicTool (2.24) on CentOS 6.

First step is to update the system to the latest and greatest version of CentOS

    yum update

The default CentOS repo does not provide all the required prerequisites, so we'll being in the EPEL repo

    yum install http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm

Now we install all the required requisites

    yum install mysql mysql-server mysql-devel httpd httpd-devel mod_perl mod_perl-devel mod_ssl curl gcc \
                make gettext gettext-devel rsync libxml2 libxml2-devel perl-Net-IP perl-XML-Parser        \
                perl-XML-LibXML perl-Digest-HMAC perl-JSON perl-RPC-XML perl-CGI perl-SOAP-Lite perl-CPAN \
                wget perl-Apache-DBI perl-Params-Validate perl-parent perl-Time-HiRes perl-MIME-Base32    \
                perl-DBIx-Simple perl-YAML expat 
    export PERL_MM_USE_DEFAULT=1 
    cpan -i Test::More
    cpan -i BIND::Conf_Parser
    cpan -i -f Net::DNS::Zone::Parser
    cpan -i -f TestConfig
    cpan -i Time::TAI64

Start services

    chkconfig mysqld on
    service mysqld start 
    chkconfig httpd on
    service httpd start

Install Nictool Server & Client

    mkdir -p /usr/local/nictool/src
    cd /usr/local/nictool/src
    rm -rf server client
    wget http://www.nictool.com/download/NicTool-2.24.tar.gz
    tar zxvf NicTool-2.24.tar.gz
    cd /usr/local/nictool
    tar zxvf src/client/NicToolClient-2.24.tar.gz
    ln -s NicToolClient-2.24 client
    tar zxvf src/server/NicToolServer-2.24.tar.gz
    ln -s NicToolServer-2.24 server
    cd /usr/local/nictool/client
    perl Makefile.PL && make && make install clean
    cd /usr/local/nictool/server
    perl Makefile.PL && make &&  make install clean

Run the install_deps scripts to make sure we got everything we need
    cd /usr/local/nictool/server 
    perl bin/nt_install_deps.pl
    cd /usr/local/nictool/client
    perl bin/install_deps.pl

Install NicTool database

    cd /usr/local/nictool/server/sql
    perl create_tables.pl

Modify nictoolserver.conf

    vi /usr/local/nictool/server/lib/nictoolserver.conf

Download httpd config and make a few changes
    
    wget -O /etc/httpd/conf.d/z_nictool.conf  http://www.nictool.com/download/nictool.conf
    sed -i '/Listen 443/d' /etc/httpd/conf.d/z_nictool.conf
    sed -i "s/dns\.example\.net/`hostname |sed 's/\./\\./g'`/g" /etc/httpd/conf.d/z_nictool.conf

Now you need to edit /etc/httpd/conf.d/ssl.conf and remove the default SSL VirtualHost entry.  Edit the file and find the line that starts with <VirtualHost _default_:443>, remove it and everything below it until you reach a line matching </VirtualHost>.  Remove that line too.

Next Reload Apache

    service httpd restart

Now you can start using nictool.  Go to https://YOUR.SERVER.IP/ and login!