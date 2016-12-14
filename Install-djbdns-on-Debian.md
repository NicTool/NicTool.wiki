    apt-get install curl gcc make rsync
    mkdir -p /root/dns
    cd /root/dns
    curl -O http://cr.yp.to/ucspi-tcp/ucspi-tcp-0.88.tar.gz
    curl -O http://cr.yp.to/daemontools/daemontools-0.76.tar.gz
    curl -O http://cr.yp.to/djbdns/djbdns-1.05.tar.gz
    tar -xzf ucspi-tcp-0.88.tar.gz 
    tar -xzf djbdns-1.05.tar.gz 
    mkdir -p /package
    chmod 1755 /package
    cd /package
    tar -xzf /root/dns/daemontools-0.76.tar.gz 
    cd admin/daemontools-0.76/
    echo gcc -O2 -include /usr/include/errno.h > src/conf-cc
    package/install 
    cd /root/dns/ucspi-tcp-0.88
    echo gcc -O2 -include /usr/include/errno.h > conf-cc
    make setup check
    cd ../djbdns-1.05
    echo gcc -O2 -include /usr/include/errno.h > conf-cc
    make setup check

    adduser tinydns
    tinydns-conf tinydns tinydns /usr/local/tinydns-nsN IP
    axfrdns-conf tinydns tinydns /usr/local/axfrdns-nsN /usr/local/tinydns-nsN IP


## Configure start script on RedHat Enterprise 6 / CentOS 6

Remove the added line from /etc/inittab.

    cd /etc/init

create a new file called svscan.conf, and put the following contents in:

    start on runlevel [12345]
    respawn
    exec /command/svscanboot

Tell init to re-read its configuration and start svscanboot:

    initctl reload-configuration
    initctl start svscan
