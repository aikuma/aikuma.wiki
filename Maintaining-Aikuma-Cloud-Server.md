Aikuma Cloud Server (ACS) is a web server providing a **minimal** API for the **central** storage and index. It allows clients to add files to the central storage, and add/remove/modify central index entries.

The code is in the cloud-server branch of the aikuma repository. Each release is assigned a tag, e.g. cloud-server-1.2.0, then made into a docker image which is added to a docker hub repository. The image is then downloaded and instantiated by on a VM.

### Creating docker image

The following shows how to create a docker image for a release.

  ```
  git checkout cloud-server-1.2.0
  cd AikumaCloudServer
  gradle distTar  # builds a distribution package
  cp build/distribution/AikumaCloudServer-1.2.0.tar pkg
  cd pkg
  ./build.sh
  ```

For the last command to run, docker must be running on the machine. Download and install boot2docker. After installation, create a docker VM, which has to be done only once.

  ```
  boot2docker init  # this needs to be done only once
  boot2docker up    # starts the docker VM
  boot2docker down  # stops it
  ```

Once the docker VM is up and running, check the docker command works.

  ```
  `boot2docker shellinit`  # export env variables; do only once per shell

  docker info
  docker images   # see what images you have
  docker ps -a    # see what _containers_ you have
  ```

If build.sh ran without any problem, the `docker images` should display created images.

  ```
  REPOSITORY     TAG     IMAGE ID      CREATED      VIRTUAL SIZE
  aikuma/aikuma  1.2.0   8673ec1cc30d  6 hours ago  836.2 MB    
  aikuma/aikuma  latest  8673ec1cc30d  6 hours ago  836.2 MB
  ```

This can be pushed to the docker hub repository.

  ```
  docker push aikuma/aikuma  # a write permission to the repo is needed
  ```

### Running docker image

The server requires a configuration file called `cloud_server.properties` to start. Modify the sample configuration file to create one.

  ```
  cd AikumaCloudServer
  mkdir config
  cp cloud_server.properties.example config/cloud_server.properties
  # now edit config/cloud_server.properties
  ```

Once the configuration part is done, the image can be instantiated as follows.

  ```
  docker run -d -v `pwd`/config:/aikuma_var/cloud_server -p 443:443 aikuma/aikuma:1.2.0
  ```

This will create a docker *container* for the ACS image, and automatically starts the server. When it starts it looks inside the /aikuma_var/cloud_server directory for the configuration file. The `-v` option mounts the config directory of the host system to the /aikuma_var/cloud_server directory of the container, where the config file will be found. The `-p` option maps a container port to a host port. Here, the same port number was used for both host and the container.

### Configuration
