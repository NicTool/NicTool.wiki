### Import

NicTool includes an [import script](https://github.com/msimerson/NicTool/blob/master/server/bin/nt_import.pl) that can import DNS data [from a tinydns data file](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Import/tinydns.pm) or import [from BIND-style (RFC 1035) zone files](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Import/BIND.pm). 

### Export methods

* [tinydns](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/tinydns.pm)
* [BIND](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/BIND.pm)
* [PowerDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/PowerDNS.pm)
* [NSD](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/NSD.pm)
* [MaraDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/MaraDNS.pm)
* [DynECT](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/DynECT.pm)