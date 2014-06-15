### Support

[FAQ](FAQ), [Message Board](http://www.tnpi.net/support/forums/index.php/board,10.0.html), [Email list](http://www.nictool.com/support/), and [Commercial support](http://www.tnpi.net/cart/index.php/categories/nictool)

[Open Issues](https://github.com/msimerson/NicTool/issues?state=open)

## Install NicTool

A NicTool installation is comprised of:

* NicTool Client: a CGI application, visible in your web browser
    * Apache / lighttpd / nginx
* NicTool API: libraries for managing DNS data programmatically
* NicTool Server: a SOAP service that the Client and API access.
    * Apache + mod_perl
    * MySQL
* NicTool Export: publish DNS data to Nameservers and DNS services (Dyn)
* NicTool Import: import DNS data into NicTool from [BIND](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Import/BIND.pm) or [tinydns](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Import/tinydns.pm)
* Nameserver(s):  BIND, tinydns, PowerDNS, MaraDNS, NSD, Knot DNS, and DynECT.

On [FreeBSD 10](Install NicTool on FreeBSD 10), [CentOS](Install NicTool on CentOS), and everywhere else: [NicToolServer](http://www.nictool.com/docs/server/install.shtml) and [NicToolClient](http://www.nictool.com/docs/client/install.shtml)

### Import

NicTool includes an [import script](https://github.com/msimerson/NicTool/blob/master/server/bin/nt_import.pl). 

## Exports

Export classes: [tinydns](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/tinydns.pm), [BIND](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/BIND.pm), [PowerDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/PowerDNS.pm), [NSD](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/NSD.pm), [MaraDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/MaraDNS.pm), and [DynECT](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/DynECT.pm)

## Future

* NicToolServer wants to be rewritten in Go or Node.js
* AJAX API that deprecates both SOAP and XML/RPC
* NicToolClient completely replaced by a JS webapp

More content is migrating in this direction.