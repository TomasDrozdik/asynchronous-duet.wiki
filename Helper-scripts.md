### [`build.sh`](./build.sh)

Build all benchmark docker images, for more information check [Benchmark Docker image](https://github.com/TomasDrozdik/asynchronous-duet/wiki/Benchmark-docker-images).

### [`move-images.sh`](./move-images.sh)

```
./move-images.sh [-s] [-l] [-d docker] <ssh_target> <target_directory> <image>...

-s for store
-l for load
-d for docker command - docker|podman
```

### [`make-archive.sh`](./make-archive.sh)

Creates `duetbench.tar.gz` with all of the saved docker images, `duet` package and `duet.yml` configuration files from the repository.

### [`run-instance.sh`](./run-instance.sh)

Initialize and run duetbench on fresh AWS Ubuntu22 AMI Instance

Prerequisites:
* Ubuntu22 EC2 instance
* Existing duetbench tar archive on remote server that is accesible for reading from the instance with `wget`
    * archive has fixed structure created by `make-archive.sh`
* Existing ftp server to publish results to on `<ftp_url>`

```
run-instance.sh <path_to_duetbench_archive> <ftp_url>
```
