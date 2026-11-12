# 1. Image Acquisition

```plain
# Pull the image online
docker pull industio/docker_rk:latest

# Import offline industio-docker_rk.tar.gz Dropbox path https://www.dropbox.com/scl/fo/uqysildiseieey0yj0hii/ABptWxI7yL3rsVQkjQKeAA0?rlkey=pzcahbcktg75ig2ljhfzoskqi&st=kzbwyggg&dl=0
docker load -i industio-docker_rk.tar.gz
```

# <font style="color:rgb(15, 17, 21);">2. Operation Steps</font>

## <font style="color:rgb(15, 17, 21);">2.1. Recreate the User Working Directory (Readable by Regular Users)</font>

```shell
mkdir -p /home/$USER/work
chmod 755 /home/$USER/work
```

## <font style="color:rgb(15, 17, 21);">2.2. Create a Container and Map the Working Directory to rk</font>

```shell
docker run -dit --name rk \
  --user 1000:1000 \
  --group-add sudo \
  -v /home/$USER/work/:/home/rk/work \
  docker_rk:latest
```

<font style="color:rgb(15, 17, 21);">Notes:</font>

+ <font style="color:rgb(15, 17, 21);">The host machine working directory</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(250, 250, 250);">/home/$USER/work</font>`<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">is mapped to</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(250, 250, 250);">/home/rk/work</font>`<font style="color:rgb(15, 17, 21);"> inside the container (under the home directory of the rk user).</font>
+ `<font style="color:rgb(15, 17, 21);background-color:rgb(250, 250, 250);">--user 1000:1000</font>`<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">corresponds to</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(250, 250, 250);">rk</font>`<font style="color:rgb(15, 17, 21);"> (UID 1000) inside the container, which is consistent with</font><font style="color:rgb(15, 17, 21);"> </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(250, 250, 250);">$USER</font>`<font style="color:rgb(15, 17, 21);"> (UID 1000) on the host machine, so the read/write permissions of the mounted directory are naturally consistent.</font>
+ `<font style="color:rgb(15, 17, 21);background-color:rgb(250, 250, 250);">-dit</font>`<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">keeps the container resident in the background (an interactive container with</font>`<font style="color:rgb(15, 17, 21);background-color:rgb(250, 250, 250);">/bin/bash</font>`<font style="color:rgb(15, 17, 21);">).</font>

## <font style="color:rgb(15, 17, 21);">2.3. Enter the Container</font>

```shell
# Enter the container (rk); all passwords are 123456
docker exec -it rk bash
```

---

# <font style="color:rgb(15, 17, 21);">3. Import SDK</font>

Place the SDK in the host machine's /home/$USER/work/ directory, then start the Docker container to build the image.

For the image building tutorial, refer to

# <font style="color:rgb(15, 17, 21);">4. Common Commands</font>

```shell
# Enter the container (rk)
docker exec -it rk bash

# Enter the container (rk, UID 1000)
docker exec -it -u 1000:1000 rk bash

# Start / stop / restart the container
docker start rk
docker stop rk
docker restart rk

# View containers and images
docker ps -a --filter name=^rk$
docker images

# If you need to recreate the container from the image
docker run -dit --name rk --user 1000:1000 --group-add sudo \
  -v /home/$USER/work/:/home/rk/work \
  docker_rk:latest
```