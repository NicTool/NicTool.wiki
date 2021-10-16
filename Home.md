### Support

[FAQ](FAQ), [Message Board](http://www.tnpi.net/support/forums/index.php/board,10.0.html), [Email list](http://www.nictool.com/support/), and [Commercial support](http://www.tnpi.net/cart/index.php/categories/nictool)

[Open Issues](https://github.com/msimerson/NicTool/issues?q=is%3Aopen)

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
    * Nameserver(s): [tinydns](Export-to-tinydns), [BIND](Export-to-BIND), [PowerDNS](Export-to-PowerDNS), [NSD](Install-NSD), [MaraDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/MaraDNS.pm), and [Knot DNS](Install-Knot).
    * DNS services: [DynECT](Export-to-DynECT-Managed-DNS)

### Future Plans / Wishlist

* NicTool Server wants to be rewritten in Go or Node.js
* NicTool Client wants to be rewritten as a JS web app [#279](https://github.com/msimerson/NicTool/discussions/279)
    * Interactive "check this zone" feature that:
        * sends a DNS query to each nameserver and validates that the NS is up-to-date.
        * performs a whois query and makes sure NS records match NicTool
        * performs a dns trace from the roots and validates the delegation
* Add a new AJAX API (deprecate SOAP and XML/RPC) [#275](https://github.com/msimerson/NicTool/discussions/275)
    * [NicTool API - get_zone_records XML error](https://www.tnpi.net/support/forums/index.php/topic,1048.0.html)
* <s>ANSI SQL, compatible with MySQL, Postgres, SQLite, etc. (work in progress)</s> [#284](https://github.com/msimerson/NicTool/discussions/284)
* External authentication providers
    * [Integrating Nictool with Active Directory](https://www.tnpi.net/support/forums/index.php/topic,941.0.html)
* Zone Templates: create a zone and designate it as a template by publishing to zero nameservers. Any zones thus designated become available in the "Templates" dropdown when creating a new zone (or batch of zones).
* Exports for additional DNS service providers (Neustar UltraDNS, Route 53, DNS Made Easy, etc.)