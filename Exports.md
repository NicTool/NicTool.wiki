### Nameserver export instructions:

The tinydns and BIND exports are the most common. PowerDNS, NSD and Knot can all serve from BIND-style zone files. PowerDNS can also serve via a tinydns data.cdb file and a pipe-backend.

* Export to [tinydns](Export-to-tinydns)
* Export to [BIND](Export-to-BIND)
* Export to [PowerDNS](Export-to-PowerDNS)
* Export to NSD
* Export to MaraDNS (new in 2013)
* Export to Knot DNS
* Export to [BIND-nsupdate](Export-to-BIND-nsupdate)

Here are performance comparisons of different DNS servers:
* [NSD4 performance measurements](http://www.nlnetlabs.nl/blog/2013/07/05/nsd4-performance-measurements/)
* [Knot DNS Benchmarks](https://www.knot-dns.cz/pages/benchmark.html)

### DNS service providers

DynECT support was added in 2014.

* [DynECT](Export-to-DynECT-Managed-DNS)

The NicTool project looks forward to supporting additional DNS service providers. Here's a couple links for comparisons of Managed DNS service providers.

* [Comparison & Analysis of Managed DNS](http://blog.cloudharmony.com/2012/08/comparison-and-analysis-of-managed-dns.html)
* [DNS reviews](http://www.dnsreviews.com)

### Export Classes

Perl modules that implement each export class (for programmers)

[tinydns](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/tinydns.pm), [BIND](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/BIND.pm), [BIND-nsupdate](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/BIND/nsupdate.pm), [PowerDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/PowerDNS.pm), [NSD](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/NSD.pm), [MaraDNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/MaraDNS.pm), [Knot DNS](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/Knot.pm), [DynECT](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/DynECT.pm)