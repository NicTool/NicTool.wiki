# __IMPORTANT__

This guide is unfinished. When completed, this message will be removed.

# Overview

This guide will go into how to build and run NicTool with the Dockerfiles in the repo. This is not intended to be a tutorial on Docker itself and doesn't cover installation and set up of Docker. At the end of this guide, an example using Docker Compose to coordinate running of the individual components is included.

This guide separates the responsibilities of NicTool into two main components/containers:

* `web` - The web components of NicTool, running both the client, server and exporter with Apache2 in a single container. `supervisord` is used to handle both Apache and cron processes.
* `db` - The MySQL database.

## Set Up Networking

Set up a bridge network that the NicTool container and the MySQL container can use to talk to one another.

    sudo docker network create nictool

This creates a new bridge network called "nictool" (you can choose another name if you wish). DNS resolution within this network is automatic and done by container name - the subdomain is the network name. So if you were to spin up a database on this network with a container name of `db01`, the FQDN of the container would be `db01.nictool` - even though it's not necessary to fully qualify when resolving.

## Set Up the Database

This step is required __before__ you set up the container for NicTool.

As NicTool depends on MySQL, a separate container will need to be run for the database. Alternatively, the container can just talk to a pre-existing MySQL installation. This guide covers running a MySQL container alongside the NicTool container.

For compatibility reasons, the 5.5 tag of [the official MySQL docker image](https://hub.docker.com/_/mysql/) is used. 5.6 may work, but 5.7 [does not work yet](https://github.com/msimerson/NicTool/issues/143).

While the MySQL image creates volumes on its own when you first run it as a container, it's a little more sane to create a named volume for the container to use rather than using the default.

    sudo docker volume create nt_data

This creates a volume named `nt_data` - the absolute path on the Docker host will be `/var/lib/docker/volumes/nt_data/_data` - when we start the container, we'll tell it to map our named volume to `/var/lib/mysql` in the container. This essentially allows database data to persist across container stops/starts etc.

__WARNING__: With MySQL, starting a new database container that maps to an existing volume with data in it will likely cause the new database container to crash.

The final step before running the database container is choosing a MySQL root password. Per the docs for the official MySQL Docker image, this is a required environment variable that must be passed to the container the first time it's run. Once you've chosen a password, start the container.

    sudo docker run -d -v nt_data:/var/lib/mysql --net=nictool --name=nictool-db -e MYSQL_ROOT_PASSWORD=my-secret-pw mysql:5.5

There's a lot going on with this command, so the options will be outlined below for clarity. When you run this in production, some of these options you're going to want to keep track of.

* `docker run` - Runs a container on a specified image. If the image is not found locally it will be pulled from Docker Hub.
* `-d` - Runs the container in detached mode.
* `-v nt_data:/var/lib/mysql` - Maps the `nt_data` named volume to `/var/lib/mysql` within the container.
* `--net=nictool` - Connects the container to the `nictool` network.
* `--name=nictool-db` - Sets the container's name. If left out, a name will be automatically chosen. __Keep track of this for production__
* `-e MYSQL_ROOT_PASSWORD=my-secret-pw` - Sets the `MYSQL_ROOT_PASSWORD` environment variable to `my-secret-pw` and passes it into the container. __Keep track of this for production__.
* `mysql:5.5` - Specifies the name of the image and its tag, which is 5.5. If the tag is left out, the `latest` tag is implied.

If all goes well, you should have your database container up and running. Verify with `docker ps`.

__NOTE__: No port mappings have been performed here because the assumption is that only NicTool will talk to this database over the `nictool` bridge network, but if desired you can expose TCP:3306 in order to access the database from elsewhere outside the docker host.

## Set Up NicTool

During the build, the NicTool Dockerfile does the following things for you:
* Runs Debian 8.8 as a base
* Installs any system dependencies for running NicTool
* Sets up the NicTool database
* Creates a `nictool` user
* Generates an SSH key for the `nictool` user to be installed in `authorized_keys` on your DNS servers
* Generates a self-signed SSL certificate + key
* Runs Apache2 in the foreground.

### The `nt_vars` File

The Dockerfile uses some environment variables that are copied to the image and sourced during the build process. These variables are stored in a file called `nt_vars` - this file __must exist__ in the same directory as the Dockerfile or the build will fail. After the variables are used, the file is deleted from the image and the variables are unset. Here's a list of each environment variable and what it needs to be set to:

* `DB_HOSTNAME` - the hostname of the database (the value set for this __MUST__ match the container name you specified for your database earlier)
* `DB_ROOT_PASSWORD` - the MySQL root password (the value set for this __MUST__ match the `MYSQL_ROOT_PASSWORD` environment variable you used when you started your MySQL container)
* `NICTOOL_DB_NAME` - the name for the NicTool database
* `NICTOOL_DB_USER` - the MySQL user for the NicTool database
* `NICTOOL_DB_USER_PASSWORD` - the password for the MySQL user for the NicTool database
* `ROOT_USER_EMAIL` - the e-mail address for the root user of the NicTool Web UI
* `ROOT_USER_PASSWORD` - the password for the root user of the NicTool Web UI
* `CERT_CN` - the common name for the SSL certificate (eg nictool.example.com)
* `CERT_COUNTRY` - 2-letter country code for the SSL certificate
* `CERT_STATE` - state/province for the SSL certificate
* `CERT_LOCALITY` - city name/locality for the SSL certificate
* `CERT_ORG` - the name of the organization for the SSL certificate
* `CERT_OU` - the organizational unit of the organization for the SSL certificate
* `CERT_EMAIL` - the e-mail address for the SSL certificate

Here's an example of a complete `nt_vars` file:

    DB_HOSTNAME="nictool-db"
    DB_ROOT_PASSWORD="sup3rs3kr1t"
    NICTOOL_DB_NAME="nictool"
    NICTOOL_DB_USER="nictool"
    NICTOOL_DB_USER_PASSWORD="n1ct00l!"
    ROOT_USER_EMAIL="jensenja@gmail.com"
    ROOT_USER_PASSWORD="d3adb33f"
    CERT_CN="dns-manage.jensen.home"
    CERT_COUNTRY="US"
    CERT_STATE="Virginia"
    CERT_LOCALITY="Herndon"
    CERT_ORG="JJ Inc."
    CERT_OU="IT"
    CERT_EMAIL="jensenja@gmail.com"

    export DB_HOSTNAME
    export DB_ROOT_PASSWORD
    export NICTOOL_DB_NAME
    export NICTOOL_DB_USER
    export NICTOOL_DB_USER_PASSWORD
    export ROOT_USER_EMAIL
    export ROOT_USER_PASSWORD
    export CERT_CN
    export CERT_COUNTRY
    export CERT_STATE
    export CERT_LOCALITY
    export CERT_ORG
    export CERT_OU
    export CERT_EMAIL

### Other Configuration Files

In addition to the `nt_vars` file, a couple other files are required alongside the Dockerfile:

* `nictool.conf` - the Apache vhost declarations for NicTool. You __MUST__ edit this to change the `ServerName` directives to fit your environment.
* `nictoolclient.conf` - NicTool client configuration. You *can* edit this, but the defaults are usually fine.
* `nictoolserver.conf` - NicTool server configuration. You __MUST__ edit this to reflect your database connection settings.

### Building the Image

In order for `create_tables.pl` to run when you build the NicTool image for the first time, you'll need to attach it to the bridge network you created earlier. You can do this on the command line.

    sudo docker build --network=nictool -t nictool-web .

It's assumed that you run this within the same directory as the Dockerfile and the required configuration files (`nt_vars`, `nictool.conf`, `nictoolclient.conf`, `nictoolserver.conf`). The `-t nictool-web` specifies the tag for the created docker image. Since there's no specified version (eg `nictool-web:1.0`) then the `latest` tag is implied here.

### Running the Image

After the build process completes, fire up the image, exposing 80 and 443. You'll also need to attach it to your bridge network so the webserver can communicate with the database server.

    sudo docker run -d -p 80:80 -p 443:443 --net=nictool --name=nictool-web nictool-web

You should now be able to access NicTool in a browser by accessing the IP or FQDN of your Docker host. __Note__: If you also want to expose the port for the SOAP API from the container to the Docker host, you could add another `-p 8082:8082` flag to the commandline.