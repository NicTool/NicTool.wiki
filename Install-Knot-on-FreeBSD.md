### Install

    pkg install knot

### Configure

    echo 'knot_enable="YES"' >> /etc/rc.conf
    echo 'knot_config="/usr/local/etc/knot/knot.conf"' >> /etc/rc.conf
    cp /usr/local/etc/knot/knot.sample.conf /usr/local/etc/knot/knot.conf

    $EDITOR /usr/local/etc/knot/knot.conf
    
Add the line:

    include "/usr/local/nictool/ns1.example.com/data-ns1.example.com/knot.conf.nictool";

### Start

    service knot start