### Install

    pkg install knot

### Configure

    echo 'knot_enable="YES"' >> /etc/rc.conf
    echo 'knot_config="/usr/local/etc/knot/knot.conf"' >> /etc/rc.conf
    cp /usr/local/etc/knot/knot.sample.conf /usr/local/etc/knot/knot.conf

### Start

    service knot start