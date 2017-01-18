# DEPRECATED AS OF 0.3.0

Dockerfile:

    FROM ubuntu:14.04
    RUN apt-get -y update && apt-get install -y jsvc
    COPY greg.script /etc/init.d/greg
    COPY gReg /usr/local/gReg
    CMD service greg stop && service greg start

Configfile:

    port_server=5002
    new_dht_system=0
    network_interface=eth0
    known_hosts=130.149.22.133
    port_dht=5001

For some reason, this does not compile/build on my MacOSX. Hence, here are the instructions to build the container:

0. Create empty dir, e.g. `gregdocker/`
1. Create file `gregdocker/Dockerfile`. Paste the lines from the Dockerfile listed above to this file.
2. Build dev-gregistry-global project as described here: https://github.com/reTHINK-project/dev-registry-global/wiki/Building-GReg-via-Eclipse-Maven. Place folder `gReg/` from `eclipseproject/dev-registry-global/target/` in this folder.
3. Create file `gregdocker/gReg/greg.config`. Paste content for the configfile as listed above.
4. Create file `gregdocker/greg.script`. Paste content as described here into the file: https://github.com/reTHINK-project/dev-registry-global/wiki/Deployment-on-Debian-Ubuntu (don't forget to add execution rights)
5. Run `docker build .`