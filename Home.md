### Support

[FAQ](FAQ), [Message Board](http://www.tnpi.net/support/forums/index.php/board,10.0.html), [Email list](http://www.nictool.com/support/), and [Commercial support](http://www.tnpi.net/cart/index.php/categories/nictool)

[Open Issues](https://github.com/msimerson/NicTool/issues?state=open)

### NicTool Overview

A NicTool installation is comprised of:

* NicTool Client: a CGI application, visible in your web browser
    * Apache / lighttpd / nginx
* NicTool API: libraries for managing DNS data programmatically
* NicTool Server: a SOAP service used by the Client and API
    * Apache + mod_perl
    * MySQL
* NicTool Import: [import](https://github.com/msimerson/NicTool/blob/master/server/bin/nt_import.pl) DNS data into NicTool from [BIND](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Import/BIND.pm) or [tinydns](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Import/tinydns.pm)
* NicTool Export: publish DNS data to Nameservers and DNS service providers
    * Nameserver(s): [tinydns](Export-to-tinydns), [BIND](Export-to-BIND), [PowerDNS](Export-to-PowerDNS), [NSD](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/NSD.pm), [MaraDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/MaraDNS.pm), and Knot DNS.
    * DNS services: [DynECT](Export-to-DynECT-Managed-DNS)

### Future Plans / Wishlist

* NicTool Server wants to be rewritten in Go or Node.js
* NicTool Client wants to be rewritten as a JS web app (this is slowly happening)
    * Interactive "check this zone" feature that:
        * sends a DNS query to each nameserver and validates that the NS is up-to-date.
        * performs a whois query and makes sure NS records match NicTool
        * performs a dns trace from the roots and validates the delegation
    * make NS new/edit form dynamic, like current zone record editor
* Add a new AJAX API (deprecate SOAP and XML/RPC)
    * [NicTool API - get_zone_records XML error](https://www.tnpi.net/support/forums/index.php/topic,1048.0.html)
* ANSI SQL, compatible with MySQL, Postgres, SQLite, etc. (work in progress)
* External authentication providers
    * [Integrating Nictool with Active Directory](https://www.tnpi.net/support/forums/index.php/topic,941.0.html)
* Zone Templates: create a zone and designate it as a template by publishing to zero nameservers. Any zones thus designated become available in the "Templates" dropdown when creating a new zone (or batch of zones).
* Exports for additional DNS service providers (Neustar UltraDNS, Route 53, DNS Made Easy, etc.)