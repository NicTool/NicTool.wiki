### Install

    pkg -y install nsd

### Configure

    echo 'nsd_enable="YES"' >> /etc/rc.conf
    nsd-control-setup
    cp /usr/local/etc/nsd/nsd.conf.sample /usr/local/etc/nsd/nsd.conf
    vim /usr/local/etc/nsd/nsd.conf

Enable the remote-control options.

### start NSD

    service nsd start
