### Nameserver Setup

To use the DynECT export, one needs a DynECT account. In the NicTool web interface, in the Nameserver edit screen, enter the three login credentials (Customer:Username:Password) into the Remote Login field, separated by colons.

### Differences

Every other type of NicTool export expects that the entire export will succeed or fail. With Dyn exports, it is quite likely that most of the domains will publish and a few will not. There are a variety of reasons why a particular zone may be unable to publish on Dyn:

1. The domain already exists in another Dyn customer's account.
2. ...fill this in as experienced...

Because there are a number of valid reasons why a particular domain might fail to export to Dyn, the export process logs the error and continues.

### Data Hygiene

If a set of DNS data is not rigorously cleansed, there's a very good chance that domains in the set have been transferred away. While this poses no problems on self-hosted DNS, those domains may fail to export to Dyn if the transferred domains receiver also hosts their DNS on Dyn. The only proper solution to this issue is to cleanse the DNS data. A suggested method for cleansing a data set is to perform a DNS trace (see *[drill -T](http://www.nlnetlabs.nl/projects/ldns/)*) for the domain. If you get results and your nameservers aren't in the list, it's likely time to purge the domain.

### NS aesthetics

Dyn publishes its own nameserver names in the responses it serves. This may not be what you desire or expect. This is best illustrated by example. I have an existing set of nameservers: ns1, ns2, and ns3.cadillac.net. While authoring the Dyn export module, I added a fourth NS to the mix: ns4.cadillac.net. Because there are 4 NS records attached to my Dyn account (ns1-4.p12.dynect.net), I set up four A records (and two AAAA records) for ns4.cadillac.net, as can be seen here:

    $ dig ns4.cadillac.net. @ns1.cadillac.net. +short A
    208.78.70.12
    208.78.71.12
    204.13.251.12
    204.13.250.12
    $ dig ns4.cadillac.net. @ns1.cadillac.net. +short AAAA
    2001:500:90:1::12
    2001:500:94:1::12

