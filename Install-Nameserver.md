### Install Nameserver

* [djbdns on FreeBSD](Install-djbdns-on-FreeBSD)
* [djbdns on CentOS](Install-djbdns-on-CentOS)
* [Knot](Install-Knot)
* [NSD](Install-NSD)
* [MaraDNS](Install-MaraDNS)

BIND needs no install instructions as it's very portable and already installed on most Unix-like systems.  All nameservers except tinydns and MaraDNS can read from BIND-style zone files. Like tinydns, NSD compiles all the data into a database which it serves from. 

### References

* [Comparison of DNS server software](https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software) at Wikipedia
* [Alternative DNS Servers](https://affiliate-program.amazon.com/gp/associates/network/build-links/individual/simple-get-html.html?ie=UTF8&asin=0954452992&assoc_ss_ref=http%3A%2F%2Fwww.amazon.com%2Fgp%2Fproduct%2F0954452992&parentASIN=0954452992) at Amazon

**TL:DR;** BIND aims to support every DNS feature possible. NSD, Knot, and Yadifa aim to be fast and secure. Tinydns is secure and fast.

### Performance comparisons:

* [NSD4 performance measurements](http://www.nlnetlabs.nl/blog/2013/07/05/nsd4-performance-measurements/) comparing BIND, NSD, Knot, and Yadifa
* [Knot DNS Benchmarks](https://www.knot-dns.cz/pages/benchmark.html) with BIND, Knot, NSD, and PowerDNS
* [Yadifa benchmarks](http://www.yadifa.eu/benchmark) with Knot, NSD, and BIND 9

**TL;DR** NSD, Knot, and Yadifa scale really really well. Tinydns was always faster than BIND. PowerDNS is comparable to BIND.

Comparison of managed DNS service providers.

* [Comparison & Analysis of Managed DNS](http://blog.cloudharmony.com/2012/08/comparison-and-analysis-of-managed-dns.html)
* [DNS reviews](http://www.dnsreviews.com)

### DNS Server Security

* [DNS Security Issues](http://maradns.samiam.org/DNS.security.comparison.txt) summarized by Sam (author of MaraDNS)
* [CVE details](http://cvedetails.com/index.php)

Where it wasn't a much work *cough*not BIND*cough*, I excluded vulnerabilities that applied to the recursive portions of a DNS package. Example: djbdns had 3 CVEs for dnscache and 0 for tinydns.

**TL;DR** In order of fewest vulnerabilities: tinydns (0), Knot (0), [NSD](http://www.cvedetails.com/product/17420/Nlnetlabs-NSD.html?vendor_id=9613) (2), [MaraDNS](http://www.cvedetails.com/product/2543/Maradns-Maradns.html?vendor_id=1470) (12), [PowerDNS](http://www.cvedetails.com/product/4958/Powerdns-Powerdns.html?vendor_id=2834) (8), [BIND](http://www.cvedetails.com/vulnerability-list/vendor_id-64/product_id-144/ISC-Bind.html) (78)