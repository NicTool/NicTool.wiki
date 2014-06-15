### Nameserver Setup

To use the DynECT export, one needs a DynECT account. In the NicTool web interface, in the Nameserver edit screen, enter the three login credentials (Customer:Username:Password) into the Remote Login field, separated by colons.

### Differences

Every other type of NicTool export expects that the entire export will succeed or fail. With Dyn exports, it is quite likely that most of the domains will publish and a few will not. There are a variety of reasons why a particular zone may be unable to publish on Dyn:

1. The domain already exists in another Dyn customer's account.
2. ...fill this in as experienced...

Because there are valid reasons why a particular domain fails to export to Dyn, the export process logs the error and continues. Failing to export *some* domains can still yield a successful export run.

Exports are per-nameserver, periodic, and optionally incremental. For incremental exports, only the domains that have *changed* since the last successful export are processed. If you had 10,000 domains and 5 changed each minute, incremental exports would look like this:

1. 10,000 domains, no previous success, 10,000 exported
2. 10,000 domains, 5 changes, 5 exported
3. 10,005 domains, 10 changes, 10 exported

This is almost always The Right Thing. But what about those 150 domains that failed to import during the first export? Not exporting them on subsequent exports is probably correct for most of them. But what about the rest? Until they are 'changed,' they will not attempt publishing to Dyn again. At this time, there is insufficient operational experience to handle those errors in an automated fashion. Parse the logs, examine each one, and then adjust accordingly (see also: Data Hygiene).

### Data Hygiene

If a set of DNS data is not rigorously cleansed, there's a very good chance that domains in the set have been transferred away. While this poses no problems on self-hosted DNS, those domains may fail to export to Dyn if the transferred domains receiver also hosts their DNS on Dyn.

If data are left in this state, the quantity of spurious errors in the export logs will mask any legitimate errors that need attention. The only proper solution is to cleanse the DNS data. A suggested method is to perform a DNS trace (see *[drill -T](http://www.nlnetlabs.nl/projects/ldns/)*) for each domain. If results do not contain your nameservers, it's likely time to purge the domain.

### NS aesthetics

Dyn publishes its own nameserver names in the responses it serves. This may not be what you desire or expect. I'll explain by example. I have an existing set of nameservers: ns1, ns2, and ns3.cadillac.net. While authoring the Dyn export module, I added a fourth: ns4.cadillac.net. Because there are 4 NS records attached to my Dyn account (ns1-4.p12.dynect.net), I set up four A records (and two AAAA records) for ns4.cadillac.net, as can be seen here:

    $ dig ns4.cadillac.net. @ns1.cadillac.net. +short A
    208.78.70.12
    208.78.71.12
    204.13.251.12
    204.13.250.12
    $ dig ns4.cadillac.net. @ns1.cadillac.net. +short AAAA
    2001:500:90:1::12
    2001:500:94:1::12

Then I updated simerson.net to also publish to ns4.cadillac.net, as you can see here:

    $ dig simerson.net. @ns1.cadillac.net. +short NS
    ns1.cadillac.net.
    ns2.cadillac.net.
    ns3.cadillac.net.
    ns4.cadillac.net.

Notice that query was sent to one of my self-hosted nameservers. Notice the difference when I send the same query to the Dyn hosted nameservers:

    $ dig simerson.net. @ns4.cadillac.net. +short NS
    ns3.p12.dynect.net.
    ns4.p12.dynect.net.
    ns1.p12.dynect.net.
    ns2.p12.dynect.net.

The reason for that appearance is that when domains are added via the DynECT API, the NS records are stripped and Dyn inserts the Dyn nameservers associated with the account. Since I want my NS records to appear as well, I have to make 4 additional API calls to add them back. Then DNS answers from Dyn look like this:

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

The Dyn API exposes methods for managing zone records. I could have written methods that compared the zone records in NicTool against the records at Dyn, and then pushed the changes to Dyn. I actually started down this path, but quickly realized that while this would have resulted in smaller change sets, it would have required many more API requests.

Instead, if a zone has changed in NicTool, at export time it is deleted at Dyn and uploaded anew. Most zones are very small so any increase in bytes transferred is worth the reduction in API requests.