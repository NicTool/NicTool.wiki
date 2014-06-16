### Nameserver Setup

To use the [DynECT export](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/DynECT.pm), one needs a DynECT account. In the NicTool web interface, in the Nameserver edit screen, enter the three login credentials (Customer:Username:Password) into the Remote Login field, separated by colons.

### Differences

Every other type of NicTool export expects that the entire export will succeed or fail. With Dyn exports, it is quite likely that most of the domains will publish and a few will not. One reason a domain may be unable to publish on Dyn is that the domain already exists in another Dyn customer's account.

Because there are valid reasons for import failures, the export process logs any errors and continues. Failing to export *some* domains can still yield a successful export run.

Exports are per-nameserver, periodic, and optionally incremental. For incremental exports, only the domains that have *changed* since the last successful export are processed. If you had 10,000 domains and 5 changed each minute, incremental exports would look like this:

1. 10,000 domains, no previous success, 10,000 exported
2. 10,000 domains, 5 changes, 5 exported
3. 10,005 domains, 10 changes, 10 exported

This is almost always The Right Thing. But what about those 150 domains that failed to export during the first run? Not exporting on subsequent runs is probably correct. Except when its not. Until those failed zones are 'changed,' they will not attempt publishing to Dyn again. At this time, there is insufficient operational experience to handle those errors in an automated fashion. Parse the logs, examine each one, and then adjust accordingly (see also: Data Hygiene).

### Data Hygiene

If a set of DNS data is not rigorously cleansed, there's a good chance that domains in the set have been transferred away. While this poses no problems on self-hosted DNS, those domains may fail to export to Dyn if the transferred domains receiver also hosts their DNS on Dyn.

If a data set is left in this state, the quantity of spurious errors in the export logs will mask legitimate errors that need attention. The solution is to cleanse the DNS data. A suggested method is to perform a DNS trace (see *[drill -T](http://www.nlnetlabs.nl/projects/ldns/)*) for each domain. If results do not contain your nameservers, it's likely time to purge the domain.

### NS aesthetics

Dyn publishes its own nameserver names in the responses it serves. This may not be what you desire or expect. I'll explain by example. I have a set of nameservers: ns1, ns2, and ns3.cadillac.net. While authoring the Dyn export module, I added a fourth: ns4.cadillac.net. Because there are 4 NS records attached to my Dyn account (ns1-4.p12.dynect.net), I set up four A records (and two AAAA records) for ns4.cadillac.net, as can be seen here:

    $ dig ns4.cadillac.net. @ns1.cadillac.net. +short A
    208.78.70.12
    208.78.71.12
    204.13.251.12
    204.13.250.12
    $ dig ns4.cadillac.net. @ns1.cadillac.net. +short AAAA
    2001:500:90:1::12
    2001:500:94:1::12

Then I updated simerson.net to publish to ns4.cadillac.net, as shown:

    $ dig simerson.net. @ns1.cadillac.net. +short NS
    ns1.cadillac.net.
    ns2.cadillac.net.
    ns3.cadillac.net.
    ns4.cadillac.net.

Notice that query was sent to a self-hosted nameserver. When I send the same query to a Dyn hosted nameserver I get this:

    $ dig simerson.net. @ns4.cadillac.net. +short NS
    ns3.p12.dynect.net.
    ns4.p12.dynect.net.
    ns1.p12.dynect.net.
    ns2.p12.dynect.net.

The reason for that appearance is that when domains are added via the DynECT API, the NS records are stripped and Dyn inserts the nameservers associated with the account. Since I want my NS records, I have to make 4 additional API calls to add them back. Then answers from Dyn look like this:

    $ dig simerson.net. @ns4.cadillac.net. +short NS
    ns3.p12.dynect.net.
    ns4.p12.dynect.net.
    ns1.p12.dynect.net.
    ns1.cadillac.net.
    ns2.cadillac.net.
    ns3.cadillac.net.
    ns4.cadillac.net.
    ns2.p12.dynect.net.

If I were concerned about the appearance and/or branding of my DNS, I might prefer that only my domain name(s) show in the NS results. Attempts to achieve that result by [deleting the Dyn branded NS records](https://help.dynect.net/delete-ns-records-api/) are met with "delete: Cannot delete service NS record" errors. 

### Dual Stack (IPv4 & IPv6)

If the server making the connections to the [DynECT Managed DNS API](https://help.dynect.net/dns-api-knowledge-base/) is dual stack and alternates between IPv4 and IPv6, the API will only accept the session token in requests from the protocol that initiated the session. If the client OS alternates between the two, a portion of API requests will fail. Since the NicTool export doesn't choose which protocol to use (and can't, without skipping SSL hostname validation), this issue can only be worked around by using only IPv4 or only IPv6. This bug was reported to Dyn on June 3, 2014.

### Import Method

The Dyn API exposes methods for managing zone records. I started writing methods that compared the zone records in NicTool against the records at Dyn. I quickly realized that while this would have resulted in smaller change sets, it would have required many more API requests.

Instead, if a zone has changed in NicTool, it is deleted at Dyn and uploaded anew. Most zones are very small so any increase in bytes transferred is worth the reduction in API requests.

### Acknowledgements

DynECT support funded by [Miva Merchant](http://www.mivamerchant.com) and graciously donated to the NicTool project