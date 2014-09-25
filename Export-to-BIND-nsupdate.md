### [NicToolServer::Export::BIND::nsupdate](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/BIND/nsupdate.pm)

Export DNS information from NicTool as BIND zone updates. These exports are suitable for any running DNS server that accepts nsupdate inserted entries.

The exports are done as both a full kickstart for each zone file, as well as a delta since the last run (nsupdate.log) which can be inserted each run to ensure zones are updated with the latest changes

### nsupdate.log

This exports a nsupdate.log file with the changes that have occured since the last run. This file should be injected into the named server using nsupdate and is currently set up to handle a key if required.

### Key based nsupdates (recommended!)
Generate the keyfile with dnssec-keygen and insert the name and path of the keyfile into nsupdate.pm.
You can generate the keyfile with:
   dnssec-keygen -a hmac-md5 -b 128 -n ENTITY **key name here**

Ensure the key is also in your named.conf / included in named as needed and the allow is also configured correctly to allow based on the key

Note: If you are loading the key into named from an included named formatted keyfile, that same keyfile can also be used by nsupdate to do the insert saving you having to keep multiple key formats for each to use seperately.

Note2: More information can be found across the internet, this link details the basic named configuration process: http://caunter.ca/nsupdate.txt

### NicTool Forum threads:

* [Using nictool to push dns updates via nsupdate](https://www.tnpi.net/support/forums/index.php/topic,1050.0.html)