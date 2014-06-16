### [NicToolServer::Export::BIND::nsupdate](https://github.com/msimerson/NicTool/blob/master/server/lib/NicToolServer/Export/BIND/nsupdate.pm)

Export DNS information from NicTool as BIND zone updates. These exports are suitable for any running DNS server that accepts nsupdate inserted entries.

The exports are done as both a full kickstart for each zone file, as well as a delta since the last run (nsupdate.log) which can be inserted each run to ensure zones are updated with the latest changes

### nsupdate.log

This exports a nsupdate.log file with the changes that have occured since the last run. This file should be injected into the named server using nsupdate and is currently set up to not use a key (use IP restrictions to secure your dynamic updates)

A key secured method will be added at a later date.

### NicTool Forum threads:

* [Using nictool to push dns updates via nsupdate](https://www.tnpi.net/support/forums/index.php/topic,1050.0.html)