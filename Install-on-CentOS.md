When installing NicTool on CentOS, especially a minimal install, it's necessary to manually install a few dependencies first. Run these commands, and then continue with the normal NicTool install instructions.

    yum install mysql mysql-server mysql-devel
    chkconfig mysqld on
    service mysqld start

    yum install httpd httpd-devel mod_perl mod_perl-devel mod_ssl 
    chkconfig httpd on
    service httpd start

    yum install curl gcc make gettext gettext-devel rsync libxml2 libxml2-devel
    yum install perl-Net-IP perl-XML-Parser perl-XML-LibXML perl-Digest-HMAC

