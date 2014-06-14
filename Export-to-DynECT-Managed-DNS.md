### Nameserver Setup

To use the DynECT export, one needs a DynECT account. In the NicTool web interface, in the Nameserver edit screen, enter the three login credentials (Customer:Username:Password) into the Remote Login field, separated by colons.

### Differences

Every other type of NicTool export expects that the entire export will succeed or fail. With Dyn exports, it is quite likely that most of the domains will publish and a few will not. There are a variety of reasons why a particular zone may be unable to publish on Dyn:

1. The domain already exists in another Dyn customer's account.
2. ...fill this in as experienced...

### Data Hygiene

If a set of DNS data is not rigorously cleansed, there's a very good chance that domains in the set have been transferred away. While this poses no problems on self-hosted DNS, those domains may fail to export to Dyn if the transferred domains receiver also hosts their DNS on Dyn. The only proper solution to this issue is to cleanse the DNS data. A suggested method for cleansing a data set is to perform a DNS trace (see *[drill -T](http://www.nlnetlabs.nl/projects/ldns/)*) for the domain. If you get results and your nameservers aren't in the list, it's likely time to purge the domain.
