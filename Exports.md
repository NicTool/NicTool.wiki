### Nameserver export instructions:

The tinydns and BIND exports are very popular and robust. Since NSD and Knot serve from BIND-style zone files, they too work well with just a bit more effort to configure. PowerDNS can also served from BIND-style zone files (robust) or via a pipe-backend. The pipe-backend is sporadically maintained and may require additional effort. MaraDNS support is new in 2013 but should work well.

* [tinydns](Export-to-tinydns)
* [BIND](Export-to-BIND)
* [PowerDNS](Export-to-PowerDNS)
* NSD
* MaraDNS
* Knot DNS
* [BIND-nsupdate](Export-to-BIND-nsupdate)

### DNS service providers

DynECT support is new in 2014. Dyn has an excellent DNS platform and exports to their API work well, with caveats.

* [DynECT](Export-to-DynECT-Managed-DNS)

### Export Classes

Perl modules that implement each export class (for programmers)

[tinydns](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/tinydns.pm), [BIND](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/BIND.pm), [BIND-nsupdate](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/BIND/nsupdate.pm), [PowerDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/PowerDNS.pm), [NSD](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/NSD.pm), [MaraDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/MaraDNS.pm), [Knot DNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/Knot.pm), [DynECT](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/DynECT.pm)