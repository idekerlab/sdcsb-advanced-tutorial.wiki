1. [Download Installer](https://github.com/boot2docker/osx-installer/releases/tag/v1.5.0)
1. Double-click to install
1. Open terminal
1. Check boot2docker is available or not:

```bash
~  ᐅ boot2docker -v version
Boot2Docker-cli version: v1.5.0
Git commit: ccd9032
```

1. ```boot2docker init```
1. ```boot2docker start```
```bash
~  ᐅ boot2docker start
Waiting for VM and Docker daemon to start...
....................................ooooooooooooooooooooooooooooo
Started.
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/ca.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/cert.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/key.pem

To connect the Docker client to the Docker daemon, please set:
    export DOCKER_HOST=tcp://192.168.59.103:2376
    export DOCKER_CERT_PATH=/Users/kono/.boot2docker/certs/boot2docker-vm
    export DOCKER_TLS_VERIFY=1
```

