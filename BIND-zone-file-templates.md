## Templates

Paul Hamby contributed a patch to add support for zone templates. By default, a line such as this is added for each zone:

    zone "example.com"  IN { type master; file "/etc/namedb/nictool/example.com"; };

Templates provide a way to customize the additions that NicTool makes to named.conf.

Templates are configured by creating a 'templates' directory in the NS export directory (as defined within the NicTool nameserver config). Populate the templates directory with a 'default' template, and/or templates that match specific zone names.

## Example template

    zone "ZONE" {
       type master;
       file "/etc/namedb/master/ZONE";
       notify yes;
       also-notify {
           10.1.1.1;
       };
       allow-transfer {
           10.1.1.1;
       };
    };

Any instances of the keyword ZONE in a template are replaced by the zone name.
