# Export to BIND setup

## There are 2 ways to export to BIND

1. Run nt_export on the BIND nameserver

    This is generally only used when BIND is running on the same server as NicTool Server. Just configure the data directory in the web interface to export to /etc/namedb/nictool. If the nictool export user has permission to write there, it will. Otherwise, it exports to a data directory in the exports working directory, expecting you to export via method #2.

    One should not entertain using this method with remote BIND installs. The remote nameserver would need the mysql client installed and permission to connect to the NicTool database to export the data.

2. Run nt_export on the NicTool server and push data to the remote NS

These directions assume you already have [NicTool Server installed](http://www.nictool.com/docs/server/install.shtml).

    # cd /usr/local/nictool; mkdir ns1.example.com
    # cd ns1.example.com
    # ln -s ../server/bin/nt_export.pl
    # su -m nictool -c ./nt_export.pl

If NicTool Server is set up according to the instructions, the export script will connect to the nictool database and display of list of your nameservers. Choose the correct NSID and run the export:

    # su -m nictool -c './nt_export.pl -nsid 4'

You should see some output explaining what just happened:

    nsid 4 reading DB settings from ../server/lib/nictoolserver.conf
    nsid 4 has 256 zones, 0 changed, export dir (/etc/namedb/nictool) not writable, created /usr/local/nictool/ns1.example.com/data-ns1.example.com, exiting

The export just ran, but since no changes have been made since the last success export, it didn't export anything. So we force it to export:

    # su -m nictool -c './nt_export.pl -nsid 4 -force'

And now we get export results:

    nsid 4 reading DB settings from ../server/lib/nictoolserver.conf
    nsid 4 has 256 zones, 0 changed, export dir (/etc/namedb/nictool) not writable, forced, retrieved 256 zones, exported, complete

If we look in your export directory, we'll see the appearance of a new directory, and a new file:

    # ls
    data-ns1.example.com	nt_export.pl		run

The _run_ file has instructions for execution via daemontools, cron, or manually. The manual export is enabled by default and should look quite familiar. The data directory is populated with all the NicTool zones that publish to that nNS. There's also a special file: named.conf.nictool. That file needs to be included in your main named.conf as described below.

Congratulations. Your data is sitting in BIND format, ready to get served. Now it needs to get push out to your nameserver.

# Push the data to the BIND server(s)



# Configure BIND

Add an include directive within the options section of /etc/namedb/named.conf that includes the list of nictool zones:

    include "/etc/namedb/master/named.conf.nictool";

Here are a few more settings that are appropriate for an authoritative only BIND nameserver:

    recursion no;
    allow-recursion {"none"};
    allow-transfer {"none"};

Adjust the listen-on directive, if necessary, and restart BIND.

    nscd restart

Check your syslog logs (/var/log/[messages|system|etc]) and make sure BIND likes the data. Fix any errors it complains about, and if NicTool still allows errors to be entered, open an issue on the [github issue tracker](https://github.com/msimerson/NicTool/issues?direction=desc&sort=created&state=open) so that the validation can be improved.