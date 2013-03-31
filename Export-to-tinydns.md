# install djbdns

## Patches

When building djbdns, no patches or customized versions of tinydns are necessary. NicTool's export routines use tinydns' generic record support to publish DNS records that tinydns doesn't natively support (SPF, SRV, AAAA, LOC, NAPTR, SSHFP). The djbdns IPv6 patch is not necessary to publish AAAA records, but it **is** necessary to bind tinydns to an IPv6 IP. 

# Set up tinydns service

It's a good idea to use up a special user account just for the tinydns DNS server. On the DNS server, run these commands, substituting for the local user and groups names you just set up for tinydns:

    tinydns-conf tinydns_user tinydns_group /usr/local/tinydns-ns1 10.0.0.1
    axfrdns-conf tinydns_user tinydns_group /usr/local/axfrdns-ns1 /usr/local/tinydns-ns1 10.0.0.1

## enable svscan

----- FreeBSD ports -----
    echo "svscan_enable=\"YES\"" >> /etc/rc.conf
    mkdir /var/service
    /usr/local/etc/rc.d/svscan.sh start
    ln -s /var/service /service

## start up tinydns & axfrdns

    ln -s /usr/local/tinydns/ns1 /service
    ln -s /usr/local/nictool/ns1 /service

# Set up NicTool export

Using your system password editing tools (adduser, useradd, etc), add the user 'nt_export' for the export process to run as. Then, log into the nt_user account, generate SSH keys, and install the public key into ssh://ns1.example.com:.ssh/authorized_keys:

    su - nt_export
    ssh-keygen -r
    cat .ssh/id_rsa.pub

Copy the contents of the SSH public key and paste it into the authorized_keys file on the tinydns server:

    su - tinydns_user
    ssh-keygen -r
    vi ~tinydns_user/.ssh/authorized_keys

Test by making an SSH connection from nt_export user account on the NicTool server to the tinydns account on the DNS server.

    su - nt_export
    ssh tinydns_user@ns1.example.com

You'll be prompted to accept the remote servers host key. You should then be logged in successfully. This must work in order for updates to happen automatically.

# Create the NicTool export

    mkdir -p /usr/local/nictool/ns1
    cd /usr/local/nictool/ns1
    chown nt_export ../ns1
    ln -s ../server/bin/nt_export.pl .
    setuidgid nt_export ./nt_export.pl
    setuidgid nt_export ./nt_export.pl -nsid N

The export script will connect to the database, export all the data for the selected NS, compile the 'data' file into data.cdb, and then rsync a copy of data.cdb to the remote NS. If the nictool export user has permission to SSH to the NS as the 'tinydns' user, then the export will likely succeed.

The nt_export.pl script will also leave behind a 'run' file in the export directory. The run file will perform the actual export (calling nt_export.pl with the right settings) and has instructions for use with cron, init, or daemontools. The default action is to run a manual export.

     ./run (wait 10 seconds, ignore any errors)
     Ctrl-C (cancel)
     vim run (uncomment the 'run' entry for the desired deployment model)

# Add servers to supervised directory.

