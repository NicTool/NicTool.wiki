# install djbdns

## Patches

When building djbdns, no patches or customized versions of tinydns are necessary. NicTool's export routines use tinydns' generic record support to publish DNS records that tinydns doesn't natively support (SPF, SRV, AAAA, LOC, NAPTR, SSHFP). The djbdns IPv6 patch is not necessary to publish AAAA records, but it **is** necessary to bind tinydns to an IPv6 IP. 

# Set up tinydns service

It's a good idea to use up a special user account just for the tinydns DNS server. On the DNS server, run these commands, substituting for the local user and groups names you just set up for tinydns:

    tinydns-conf tinydns_user tinydns_group /usr/local/tinydns-ns1 10.0.0.1
    axfrdns-conf tinydns_user tinydns_group /usr/local/axfrdns-ns1 /usr/local/tinydns-ns1 10.0.0.1

# Set up NicTool export

Using your system password editing tools (adduser, useradd, etc), add the user 'nt_export' for the export process to run as. Then, log into the nt_user account, generate SSH keys, and install the public key into ssh://ns1.example.com:.ssh/authorized_keys:

    su - nt_export
    ssh-keygen -r
    cat .ssh/id_rsa.pub

Copy the contents of the SSH public key and paste it into the authorized_keys file on the tinydns server:

    su - tinydns_user
    ssh-keygen -r
    vi ~tinydns/.ssh/authorized_keys


