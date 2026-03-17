1. PowerDNS [Bind zone files backend](http://doc.powerdns.com/html/bindbackend.html)

    If you choose PowerDNS as the export type, then NicTool will export as BIND-type zone files which the PowerDNS BIND backend uses. Add a section like the following to pdns.conf and you're off and running.

        launch=bind
        bind-config=/usr/local/nictool/ns1.example.com/data-ns1.example.com/named.conf.nictool
        bind-check-interval=300

2. PowerDNS NicTool backend

    Included in the NicTool Server distribution is the file bin/nt_powerdns.pl. That script is a PowerDNS coprocess backend. Edit the database connection parameters in it, configure PowerDNS to use it as a backend, and PowerDNS serves the DNS data directly from the NicTool database.

    2026 Note: See [PR #329](https://github.com/NicTool/NicTool/pull/329) for a pdns.conf example.

3. PowerDNS [tinydns backend](http://doc.powerdns.com/html/tinydnsbackend.html)

    Configure NicTool to export to tinydns. PowerDNS can serve directly from the resulting data.cdb file.

        tinydns-dbfile=/usr/local/nictool/ns1.example.com/data-ns1.example.com/data.cdb


***

### Admin Adventures with NicTool and PowerDNS

Arthur Gouros: http://arthurguru.users.sourceforge.net/blog/pdns.html