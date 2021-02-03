## From source
To install OSM Detective from the source, clone it and proceed as written in `Makefile`. **Note:** You need at least `Python 3.8`
```sh
git clone https://github.com/DearRude/osm-detective
cd osm-detective
make install
```
Then generate a [configuration](/dearrude/osm-detective/wiki/Configuration) file and edit it as you wish:
```sh
cp conf.toml.sample conf.toml
vim conf.toml
```
Now you're ready to run it through `Makefile`:
```sh
make run
```

## Docker
OSM Detective is fully dockerized in one image. You won't need more than one container if 
you want to run it as stand-alone software. Docker images can be found both on [Dockerhub](https://hub.docker.com/r/dearrude/osm-detective) and [GHCR](https://github.com/users/DearRude/packages/container/package/osm-detective) (Github Container Registry). 

First, generate a [configuration](../Configuration) file as `conf.toml`.

Now you're ready to make a docker container and mount `conf.toml` as volume.
```sh
docker run \
  --name osm-detective \
  -v $(pwd)/conf.toml:/usr/osm-detective/conf.toml \
  dearrude/osm-detective:latest
```

#### Using docker-compose
You can also run OSM Detective using docker-compose:
```
version: '3.7'
services:
  osm-detective:
    image: dearrude/osm-detective:latest
    volumes:
      - ./conf.toml:/usr/osm-detective/conf.toml
```