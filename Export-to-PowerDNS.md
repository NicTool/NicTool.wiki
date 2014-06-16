1. PowerDNS [Bind zone files backend](http://doc.powerdns.com/html/bindbackend.html)

    If you choose PowerDNS as the export type, then NicTool will export as BIND-type zone files which the PowerDNS BIND backend uses.

2. PowerDNS NicTool backend

    Included in the NicTool Server distribution is the file bin/nt_powerdns.pl. That script is a PowerDNS coprocess backend. Edit the database connection parameters in it, configure PowerDNS to use it as a backend, and PowerDNS serves the DNS data directly from the NicTool database.

3. PowerDNS [tinydns backend](http://doc.powerdns.com/html/tinydnsbackend.html)

    Configure NicTool to export to tinydns. PowerDNS can serve directly from the resulting data.cdb file. Until 2011, NicTool only exported to tinydns. There are few good reasons to choose this option any longer.


***

### Admin Adventures with NicTool and PowerDNS

Arthur Gouros: http://arthurguru.users.sourceforge.net/blog/pdns.html
