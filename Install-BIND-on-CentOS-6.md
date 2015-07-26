
## Install BIND on Cent OS 6

    yum update -y
    yum install -y bind bind-utils

## Configure BIND

    vim /etc/named.conf

Comment out the two listen-on directives, so that BIND listens on all interfaces. Also set:

````
recursion: no;
allow-recursion { "none"; };
allow-transfer { "none"; };
version "NicTool BIND";
include "/etc/named/master/named.conf.nictool";
````

## Start it up

````
mkdir /etc/named/master
touch /etc/named/master/named.conf.nictool
initctl reload-configuration
service named restart
````