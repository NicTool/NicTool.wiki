1. PowerDNS NicTool backend

    Included in the NicTool Server distribution is the file bin/nt_powerdns.pl. That script is a PowerDNS coprocess backend. Edit the database connection parameters in it, configure PowerDNS to use it as a backend, and PowerDNS serves the DNS data directly from the NicTool database.


2. PowerDNS [tinydns backend](http://doc.powerdns.com/html/tinydnsbackend.html)

    You can set up NicTool to export to tinydns and PowerDNS can serve directly from the data.cdb file. Until 2011, NicTool only exported to tinydns. I can't think of a reason to choose this option today.


3. PowerDNS [Bind zone files backend](http://doc.powerdns.com/html/bindbackend.html)

    NicTool also supports PowerDNS via PowerDNS's BIND backend. Just follow the instructions for [[Export to BIND]] and when you get to the Makefile editing portion, uncomment the entries for PowerDNS instead.


***

# Admin Adventures with NicTool and PowerDNS

Arthur Gouros: http://arthurguru.users.sourceforge.net/blog/pdns.html
