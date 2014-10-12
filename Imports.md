# Importing Data Into NicTool

## BIND



## tinydns

```
$ ./bin/nt_import.pl 
Please enter Location of file you would like to import data from: ./data-example.info
Please enter NicTool user you would like to import data as: matt
Please enter NicTool user password: Please enter are you importing from tinydns or BIND? [BIND]: tinydns
importing example.info
NS : example.info::ns1.example.com:172800
NS : example.info::ns2.example.com:172800
SOA: example.info:ns3.example.com:hostmaster.example.com:::::300:172800
created zone example.info ( 9632 )
CNAME: example.info:example.com:14400
CNAME: www.example.info:www.example.com:14400
done
```