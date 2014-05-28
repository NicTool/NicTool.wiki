# Install Perl 5

    # pkg install perl5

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

# Configure MySQL

    echo 'mysql_enable="YES"' >> /etc/rc.conf
    service mysql-server start
    cd /usr/local/nictool/server/sql
    perl create_tables.pl

# 