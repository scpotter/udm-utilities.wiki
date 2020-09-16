How to properly upgrade a container the Docker way (also the podman way):
1. Update a container
1. Stop old container
1. Remove old container
1. Start it back up

## Listing Pods
    podman ps

## Generic podman commands
    podman pull [docker.io/path/to/application]

    podman stop [containername]

    podman rm [containername]

    podman run -d ...[line from initial set it up]



## Adguard Home commands
    podman pull adguard/adguardhome

    podman stop adguardhome

    podman rm adguardhome

    podman run -d --network dns --restart always  \
        --name adguardhome \
        -v "/mnt/data/AdguardHome-Confdir/:/opt/adguardhome/conf/" \
        -v "/mnt/data/AdguardHome-Workdir/:/opt/adguardhome/work/" \
        --dns=127.0.0.1 --dns=1.1.1.1 \
        --hostname adguardhome \
        adguard/adguardhome:latest`
