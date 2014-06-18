
### install MaraDNS

On FreeBSD 10:

    pkg install maradns

On FreeBSD (ports)

    make -C /usr/ports/dns/maradns

Configure:

    echo 'maradns_enable="YES"' >> /etc/rc.conf
    service maradns start

The [MaraDNS export module](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/MaraDNS.pm) exports a mararc_databases.inc file. 

### Note

MaraDNS is still maintained but is no longer actively developed.