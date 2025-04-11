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


## Check that svscan is running

and readproctitle has no errors:

    # ps ax | egrep '(svscan|readproc)'
    13019 ?        Ss     0:00 /bin/sh /command/svscanboot
    13021 ?        S      0:00 svscan /service
    13022 ?        S      0:00 readproctitle service errors: ..............................................


## Systemd start scripts

### for daemontools

```sh
cat /lib/systemd/system/daemontools.service
[Unit]
Description=DJB daemontools
After=sysinit.target

[Service]
ExecStart=/command/svscanboot
Restart=always

[Install]
WantedBy=multi-user.target
```

### for a NS export

```
cat /lib/systemd/system/ns1-export.service
[Unit]
Description=ns1.example.com DNS Export
After=network.target

[Service]
Type=simple
User=ns-export
WorkingDirectory=/usr/local/nictool/ns1.example.com
ExecStart=perl /usr/local/nictool/server/bin/nt_export.pl -nsid 1 -daemon -pfextra
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```