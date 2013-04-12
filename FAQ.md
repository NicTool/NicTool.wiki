# Frequently Asked Questions

1. [What does NicTool need to run?](FAQ#what-does-nictool-need-to-run)
1. [What DNS servers does NicTool work with?](FAQ#what-dns-servers-does-nictool-work-with)
2. [Does NicTool support ___ Resource Records?](FAQ#does-nictool-support-___-resource-records)
3. [How does NicTool simplify DNS?](FAQ#how-does-nictool-simplify-dns)
2. [Can I run the exports on the BIND nameserver?](FAQ#can-i-run-the-exports-on-the-bind-nameserver)
3. [When does the nameserver re-read the config file?](FAQ#when-does-the-nameserver-re-read-the-config-file)
4. [Do I have to set up an export for every nameserver?](FAQ#do-i-have-to-set-up-an-export-for-every-nameserver)

*** 

### What does NicTool need to run?

NicTool is written in perl. The client can be run on any platform that has perl and a web server. It has been tested under apache and lighttpd. NicToolServer requires MySQL and Apache. NicTool is known to run on Linux, FreeBSD, MacOS X, and other UNIX-like operating systems.

***

### What DNS servers does NicTool work with?

NicTool can export to DNS servers running tinydns, BIND, PowerDNS, MaraDNS, and NSD.

***

### Does NicTool support ___ Resource Records?

NicTool currently supports the following Resource Record types: A, NS, CNAME, SOA, PTR, MX, TXT, AAAA, LOC, SRV, NAPTR, DS, SSHFP, IPSECKEY, RRSIG, NSEC, DSNKEY, NSEC3, NSEC3PARAM, and SPF. 

***

### How does NicTool simplify DNS?

NicTool provides templates that ease adding a domain, or group of domains, that share a common set of records. The NicTool API allows users and admins to perform mass DNS updates without granting extraordinary privileges. All changes made via the API are logged and visible via NicToolClient.

There are also [BIND zone templates](BIND-zone-file-templates), which do not require adding any zone records to the zones at all!

***

### When does the nameserver re-read the config file?

**Tinydns** serves directly from the compiled data.cdb file. The instant that file is compiled (by tinydns-data), it is moved into place and tinydns is serving from it.

**BIND** rereads the config file when told (rndc reload).

**PowerDNS** has an expiration timer and rechecks if zone files have been updated, and if so, automatically re-reads them.

**NSD** serves from a compiled database (similar to tinydns)

***

### Can I run the exports on the BIND nameserver?

Yes, but it is not the most secure way of doing so. It requires the BIND nameserver to have database access to the NicTool database on the NicTool Server. If the two systems are on different networks, use stunnel to encrypt the traffic between them. You will need to perform the following steps:

1. Install NicToolServer on the BIND nameserver. You will need the mysql client libraries installed.
2. Configure nictool/server/lib/nictoolserver.conf with the DSN settings.
3. Make sure that the export directory (default /etc/namedb/nictool) you specified in the NicTool configuration for that name server is writable by the NicTool export user.
4. Configure a [BIND export](Export-to-BIND) per the normal instructions

***

### Do I have to set up an export for every nameserver?

You could just set up one export. Then, edit the Makefile (that is automatically created in the export directory) and manually insert the extra rsync targets. You would change the entry that looks like this:

    remote: data.cdb
        rsync -az data.cdb tinydns@10.0.1.1:/usr/local/tinydns-ns1/root/data.cdb

To look more like this:

    remote: data.cdb
        rsync -az data.cdb tinydns@10.0.1.1:/usr/local/tinydns-ns1/root/data.cdb
        rsync -az data.cdb tinydns@10.0.1.2:/usr/local/tinydns-ns2/root/data.cdb
        rsync -az data.cdb tinydns@10.0.1.3:/usr/local/tinydns-ns3/root/data.cdb

***