    yum install curl gcc make rsync
    mkdir /root/dns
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

