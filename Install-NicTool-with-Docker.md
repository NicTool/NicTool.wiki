# Overview

This guide will go into how to build and run NicTool with the Dockerfile in the repo. This is not intended to be a tutorial on Docker. Also, I opted not to use Docker Compose for this - doing so can be left up to the reader.

## Set Up Networking

Set up a bridge network that the NicTool container and the MySQL container can use to talk to one another.

    sudo docker network create nictool

This creates a new bridge network called "nictool" (you can choose another name if you wish). DNS resolution within this network is automatic and done by container name - the subdomain is the network name. So if you were to spin up a database on this network with a container name of `db01`, the FQDN of the container would be `db01.nictool` - even though it's not necessary to fully qualify when resolving.

## Set Up the Database

As NicTool depends on MySQL, a separate container will need to be run for the database. For compatibility reasons, the 5.5 tag of [the official MySQL docker image](https://hub.docker.com/_/mysql/) is used. 5.6 may work, but 5.7 [does not work yet](https://github.com/msimerson/NicTool/issues/143).

While the MySQL image creates volumes on its own when you first run it, it's a little more sane to create a named volume for the container to use rather than using the default.

    sudo docker volume create nt_data

This creates a volume named `nt_data` - the absolute path on the Docker host will be `/var/lib/docker/volumes/nt_data/_data` - when we start the container, we'll tell it to map our named volume to `/var/lib/mysql` in the container. This essentially allows database data to persist across container stops/starts etc.

__WARNING__: With MySQL, starting a new database container that maps to an existing volume with data in it will likely cause the new database container to crash.

The final step before running the database container is choosing a MySQL root password. Per the docs for the official MySQL Docker image, this is a required environment variable that must be passed to the container the first time it's run. Once you've chosen a password, start the container.

    sudo docker run -d -v nt_data:/var/lib/mysql --net=nictool --name=nictool_db -e MYSQL_ROOT_PASSWORD=my-secret-pw mysql:5.5

There's a lot going on with this command, so the options will be outlined below for clarity.

* `docker run` - Runs a container on a specified image. If the image is not found locally it will be pulled from Docker Hub.
* `-d` - Runs the container in detached mode.
* `-v nt_data:/var/lib/mysql` - Maps the `nt_data` named volume to `/var/lib/mysql` within the container.
* `--net=nictool` - Connects the container to the `nictool` bridged network.
* `--name=nictool_db` - Sets the container's name. If left out, a name will be automatically chosen.
* `-e MYSQL_ROOT_PASSWORD=my-secret-pw` - Sets the `MYSQL_ROOT_PASSWORD` environment variable to `my-secret-pw` and passes it into the container.
* `mysql:5.5` - Specifies the name of the image and its tag, which is 5.5. If the tag is left out, the `latest` tag is implied.