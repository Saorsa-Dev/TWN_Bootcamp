# Module 7 - Containers with Docker

Module 7 is about Docker and containerization. 

#### Summary
Docker is an open source containerization platform that allows developers to package applications with all their dependencies & configurations into containers, avoiding manual installs and making development and deployment more efficient. Container artifacts are stored in container repos, e.g. dockerhub. Allows devs & ops to work together to package the application in a container with no environment config needed except container runtime. Only one command to install apps, and possible to run multiple versions of apps with no conflicts. Both VMs and Containers are virtualization technologies but containers are more efficient than VMs - faster, smaller. Important to use lean base Linux images to support this. Docker Compose is a tool for defining and running multiple docker containers, using yaml. There are a number of docker best practices to follow to allow for better security and performance.

#### Technologies used: Docker for Windows, Docker Compose, JavaScript, Node.js, MongoDB, Dockerfile, Nexus

### Demo 1 - Container vs Image

I have installed Docker on my Windows machine, v. 4.95.0 and downloaded two versions of Postgres Docker images to my machine and run them side by side

### Demo 2 - Main Docker Commands

Pulled the latest Redis image and used the following commands:

- docker pull redis (download image)
- docker images (see what image artifacts are downloaded)
- docker run redis (creates a new container from an / claims terminal)
- docker run -d redis (creates a new container from an image in detached mode / allows me to continue using terminal)
- docker ps (see running containers and associated images and other info)
- docker stop <id> (stops existing container)
- docker start <id> (starts existing container)
- docker ps -a (all containers running or not running)
- docker run -p 6000:6379 redis (bind laptop port to container port -- can use to run multiple redis images bound to different ports)
  
### Demo 3 - Debug Commands

Useful debug commands:

- docker logs <container id>
- docker logs <container name> (you can name your containers when creating them to make it easier to refer to them later)
- docker exec -it <container id> bin/bash ( -it stands for interactive terminal / will connect to container terminal as root user)

### Demo 4 - Use Docker for local development

Overview: 
- Cloned Nana's js-app locally in IntelliJ (simple JS/Node js application running on port 3000)
- Pulled Mongo DB image: docker pull mongo (pulls latest)
- Pulled TWN Mongo Express image(TWN version): docker pull techworldwithnana\mongo-express
- Run: docker network ls (to check what networks exist)
- Create network for mongo db and mongo express images: docker network create mongo-network
- Create mongo db container:
  docker run -d \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  --name mongodb
  --net mongo-network \
  mongo
- Create mongo-express db container:
  docker run -d \
  -p 8081:8081 \
  -e ME_CONFIG_MONGODB_URL=mongodb://admin:password@mongodb:27017 \
  -e ME_CONFIG_BASICAUTH_USERNAME=user \
  -e ME_CONFIG_BASICAUTH_PASSWORD=pass \
  --net mongo-network \
  --name mongo-express \
  techworldwithnana\mongo-express
- Navigated to http://localhost:8081 (mongo express UI using user/pass)
- Created new database in UI called user-account
- Created a collection within database called users
- Run the js-app by running npm install / node server.js
- Connected to app on http://localhost:3000 and edited some data and checked my user collection in mongo db and confirmed the new data entry in the GUI
- Checked the new entries in the logs using:
  docker log <container id> | tail
  docker log <container id> f (to stream the logs, add ---- as a clear mark where last change was made)

### Demo 5: Docker Compose - Running multiple services

Using Docker Compose to automate the configuration of your docker containers, stored in a .yaml file. File looks like this:

services:
  mongodb:
    image:mongo
    ports:
      -27017:27017
    environment:
      -MONGO..._USERNAME=admin 
    restart: always

Use restart: always to ensure dependency between containers (docker compose is a service orchestration tool).

No need to specify network - Docker Compose will manage that for you

Use docker-compose command from command line to work with containers (available with docker download):

  docker-compose -f mongo.yaml up (-f argument specifies file / up command starts all the containers specified in the .yaml file)

You will see that it contains the app-default network automatically

Learned that data is not persisted when containers are recreated which is inconvenient - we get around this with Docker Volumes

  docker-compose -f mongo.yaml down (shuts down all containers specified in .yaml file)

### Demo 6 - Building your own Docker Image - a blueprint for building docker images

Dockerfile is a blueprint for building docker images. The file must always be called Dockerfile with a capital "D".

<img width="638" height="461" alt="image" src="https://github.com/user-attachments/assets/9cad86be-98b3-40ef-b2c1-0fc9785555ad" />

These are the image layers for our image:

<img width="1278" height="839" alt="image" src="https://github.com/user-attachments/assets/db0e5f41-828e-43c9-8dec-f22e9d1bef8f" />

I built my-app:1.0 and ran the app as below:

<img width="1039" height="496" alt="image" src="https://github.com/user-attachments/assets/f9b4eb73-1e68-4461-9353-cda54992a72f" />

Used the following command to get to the container terminal and explore local files:

docker exec -it 2fd4b65998ef /bin/sh 

### Demo 7 -- Private Docker Repository - Push/Pull to Nexus Repository

As I have deleted by Droplet hosting Nexus, I was unable to copy Nana during the demo, but essentially she covered the following:

- In Nexus, create a new docker hosted repository (type hosted, called docker-hosted)
- Create new role called nx-docker with docker-hosted privilege and grant the role to your Nexus user
- In order to push an image to the new repository, you need to login/authenticate -- docker login is the first thing you need to do
- Edit Repository setting connectors and configure a port for docker repository (only available for docker type repository) - HTTP 8083 for example, so will be able to reach the docker repository on the Nexus IP : port, e.g. http://165.22.86.16:8081
- Need to open the port on the Droplet firewall to make it accessible
- Configure nexus token to allow connectivity to repository (called a realm) -- the token will be stored on local machine where docker image is being pushed from in a config.json file (this file gets created when connecting to any Docker repository such as Docker Hub, AWS, Docker Repository or Nexus) and contains authentication tokens
- Configure & activate Docker Bearer Token Realm
- Configure the docker-hosted repository as an insecure HTTP registry - on Linux, you edit a file called daemon.json & adding an insecure registry list to the file. On Windows using Docker Desktop (virtual machine with it's own virtual file system) -- easy way to configure id going to Docker Desktop UI -> Settings -> Docker Engine menu, append an insecure registry config to the JSON Docker daemon configuration file : "insecure-registries": ["165.22.86.16:8083"] followed by apply/restart
- docker login 165.22.86.16:8083 with username/pass (uses the token)
- docker pull 165.22.86.16:8083/my-app:1.0 (this is how it works to pull from Nexus)
- to push to Nexus, you first need to tag your image, like so: docker tag my-app:1.0 165.22.86.16:8083/my-app:1.0 
- now to push: docker push 165.22.86.16:8083/my-app:1.0
- Different layers of images in Nexus get treated separately, as blobs
- Fetch images from Nexus repository using API - curl -u user:password -X GET '165.22.86.16:8083/service/rest/v1/components?repository=docker-hosted'

### Demo 8 -- Docker Volumes

- Data not persisted in containers
- Folder in physical host file system is mounted into the virtual file system of Docker
- Data gets replicated from host to container file system on start up
- 3 volume types:
- Host volume - you decide where on the host file system the reference is made / which folder you mount into the container
- Anonymous volumes - no reference to automatically generated folder, you just have to know the path. For each container a folder gets created that is mounted
- Named volumes - like anonymous, but you can reference the volume by name, don't need to know path - preferred method
- With named volumes, you can reference the same host path and share data between containers

 ### Demo 9 - Docker Volumes in action

 - Add the following to docker-compose.yaml:
   volumes:
     mongo-date:
       driver: local
   Local refers to local directory on host. You can then refer to the mongo-data volume in your mongo-db code in the yaml file by adding:
   volumes:
     - mongo-date:/data/db
   The data above in data/db will be replicated the host and then copied to container on start up
- Tested behavior by downing the container and starting it again and the data is persisted
- Docker volume location on host: C:\ProgramData\docker\volumes

### Demo - Docker Best Practices

- Use official docker images as base image
- Latest tag is unpredictable which can break things so FIXATE the version number - the more specific the better
- Don't use full blown OS version unless required. Use leaner images - less storage space, transfer images faster when pulling/pushing   repository and less attack surface area (you can use alpine distribution for example)
- Optimize caching image layers. Can see image layers by using: docker history my-app:1.0. If nothing has changed since last image build, Docker will use the cached version. New changes will create new cached version because once a layer changes, all downstream layers need to be re-created. To get around this, order your dockerfile commands to least likely to most likely to change to make use of cached layers.
- Exclude unwanted files from project in order to reduce image size or prevent secrets from being expose. Use a .dockerignore file
- Exclude build dependencies from final image while still having them available to build the image - use multi stage build
- By default, containers run as root user - security issue, container could potentially have root access on Docker host. create a least privileged user/group and permissions. Some base images have a generic low-priv user
- Scan your images for vulnerabilities using docker scout image - must log into docker hub, e.g. docker scout cves myapp:1.0 
