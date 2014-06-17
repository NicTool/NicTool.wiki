### Install

    pkg install knot

### Configure

    echo 'knot_enable="YES"' >> /etc/rc.conf
    echo 'knot_config="/usr/local/etc/knot/knot.conf"' >> /etc/rc.conf
    cp /usr/local/etc/knot/knot.sample.conf /usr/local/etc/knot/knot.conf

    $EDITOR /usr/local/etc/knot/knot.conf
    
Add the line:

Include the knot.conf.nictool file in the Data Directory specified in the NS configuration.

    include "/var/db/knot/knot.conf.nictool";

### Start

    service knot start