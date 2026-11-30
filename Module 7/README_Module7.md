# Module 7 - Containers with Docker

Module 7 is about Docker and containerization. 

Docker is an open source containerization platform that allows developers to package applications with all their dependencies & configurations into containers, avoiding manual installs and making development and deployment more efficient. Container artifacts are stored in container repos, e.g. dockerhub. Allows devs & ops to work together to package the application in a container with no environment config needed except container runtime. Only one command to install apps, and possible to run multiple versions of apps with no conflicts. Both VMs and Containers are virtualization technologies but containers are more efficient than VMs - faster, smaller. Important to use lean base Linux images to support this. Docker Compose is a tool for defining and running multiple docker containers, using yaml. There are a number of docker best practices to follow to allow for better security and performance.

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




