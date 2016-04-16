### Install on FreeBSD 10.2

    pkg install knot1
    echo 'knot_enable="YES"' >> /etc/rc.conf
    echo 'knot_config="/usr/local/etc/knot/knot.conf"' >> /etc/rc.conf
    cp /usr/local/etc/knot/knot.sample.conf /usr/local/etc/knot/knot.conf

### Configure

Within the zone { } section of the knot.conf file, include the knot.conf.nictool file, which is located in the Data Directory specified in the NS configuration.

    $EDITOR /usr/local/etc/knot/knot.conf
    zone {
      include "/var/db/knot/knot.conf.nictool";
    }


### Start

    service knot start