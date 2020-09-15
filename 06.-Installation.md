# Prerequisites

Before you install the JusticeAI software, we recommend that you first install and configure Docker. You are then ready to fetch the codebase and begin installation. 

## Install and Configure Docker

The easiest, most consistent method for installing Docker on Ubuntu can be found at: https://get.docker.com/

run:

`curl -fsSL https://get.docker.com -o get-docker.sh`

followed by:

`bash get-docker.sh`

Once the above has been completed. Open a command prompt window and type the ‘docker’ command to confirm that the Docker service is available and returning the help guide.

## Enable GPU support for Docker

Assuming docker has been installed run the following command and install the NVIDIA Docker runtime using the script in the main project folder [GPU LINUX ONLY]:

`bash install_nvidia_docker.sh`

## Install docker-compose

Run:
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

then modify permissions:
```
sudo chmod +x /usr/local/bin/docker-compose
```

## Fetch Codebase
```
git clone https://github.com/benetech/VideoDeduplication.git
```


***


# Building and Running the Application

## Docker-Compose

The default approach to build and run the application is to use docker-compose utility.

Shortcut commands to run the application are:

* `make run` - build and run application
* `make stop` - stop application

The `make run` will ask you the following questions:

* Location of your source video files
* Availability of Nvidia GPU support for Docker (see [Enable GPU support for Docker](https://github.com/benetech/VideoDeduplication#enable-gpu-support-for-docker))
* Whether you want to use pre-built images

The [docker-compose.yml](https://github.com/benetech/VideoDeduplication/blob/master/docker-compose.yml) configuration [relies](https://docs.docker.com/compose/compose-file/#variable-substitution) on various environment variables. The only required variable is

`BENETECH_DATA_LOCATION` - path to the root folder containing your video files.

You can set environment variables in the [.env](https://docs.docker.com/compose/env-file/) file at the repository root folder.

By default docker-compose will build all required containers and assume Nvidia GPU support is available. You can also use various predefined configuration [extensions](https://docs.docker.com/compose/extends/) placed in the `./docker-compose directory` (see [./docker-compose/README.md](https://github.com/benetech/VideoDeduplication/blob/master/docker-compose/README.md))

The `make run` shortcut is a tiny wrapper around the `docker-compose` command which chooses appropriate configuration [extensions](https://github.com/benetech/VideoDeduplication/blob/master/docker-compose). If you specified the `BENETECH_DATA_LOCATION` environment variable (either in your shell or in `.env` file) you can simply execute `sudo docker-compose up -d` to run the default configuration.

The command above might throw an error if you already have postgres server running. If that's the case run `systemctl stop postgresql` (Linux) before using docker-compose or choose alternative postgres-port by setting the `BENETECH_PG_PORT` environment variable.

## Exploring Application

Once the docker-compose is running, you will be able to access the following:

1. User interface on http://localhost:5000
2. projects notebooks on http://localhost:8888
3. [pgAdmin](https://www.pgadmin.org/) on http://localhost:16543

You can check your running instances using this command:
```
sudo docker ps
```
Take note of the following names:

1. Deduplication App -> `videodeduplication_dedup-app_1`
2. User Interface -> `videodeduplication_server_1`
3. Postgres Server -> `videodeduplication_postgres_1`
4. PgAdmin -> `videodeduplication_pgadmin-compose_1`

In order to use pgAdmin, follow these instructions:

1. Go to http://localhost:1643 and use the credentials as defined on the `docker-compose.yml` file.
2. Click create new server
3. Choose a reference name for the server
4. Go the connection tab and set the host name to `postgres`, maintenance database to "videodeduplicationdb" and user / password as `postgres` and `admin`

In order to run the main scripts, simply enter the app's docker container by running the following command:

`docker exec -it videodeduplication_dedup-app_1 /bin/bash`

Once within the container, run one of the main scripts as described on the "running" section of this documentation.

## Pre-Built Images

If you don't want to build Docker images locally you can use prebuilt-images hosted on [Docker Hub](https://hub.docker.com/r/johnhbenetech/videodeduplication).

If you use `make run` command you can set `BENETECH_PREBUILT=YES` in the `.env` file.

If you use `docker-compose` explicitly you can run:
```
sudo docker-compose -f docker-compose.yml -f docker-compose/prebuilt.yml up -d
```
To pull images run:
```
docker pull johnhbenetech/videodeduplication:gpu
```
## Build Images Manually

You can build and run containers manually:
```
sudo docker build -f docker/Dockerfile.dedup-gpu -t benetech-dedup:gpu .
sudo docker build -f docker/Dockerfile.server -t benetech-server .
```