### Support

[FAQ](FAQ), [Message Board](http://www.tnpi.net/support/forums/index.php/board,10.0.html), [Email list](http://www.nictool.com/support/), and [Commercial support](http://www.tnpi.net/cart/index.php/categories/nictool)

[Open Issues](https://github.com/msimerson/NicTool/issues?state=open)

## Install NicTool

On [FreeBSD 10](Install NicTool on FreeBSD 10), [CentOS](Install NicTool on CentOS), and everywhere else: [NicToolServer](http://www.nictool.com/docs/server/install.shtml) and [NicToolClient](http://www.nictool.com/docs/client/install.shtml)

### Import

NicTool includes an [import script](https://github.com/msimerson/NicTool/blob/master/server/bin/nt_import.pl) that can import DNS data [from a tinydns data file](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Import/tinydns.pm) or import [from BIND-style (RFC 1035) zone files](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Import/BIND.pm). 

## Exports

Export classes: [tinydns](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/tinydns.pm), [BIND](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/BIND.pm), [PowerDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/PowerDNS.pm), [NSD](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/NSD.pm), [MaraDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/MaraDNS.pm), and [DynECT](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/DynECT.pm)

## Future

* NicToolServer wants to be rewritten in Go or Node.js
* AJAX API that deprecates both SOAP and XML/RPC
* NicToolClient completely replaced by a JS webapp

More content is migrating in this direction.