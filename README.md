Docker Learning Journey

This repository documents my hands-on journey of learning Docker — starting from the very basics and going all the way to images, containers, networking, volumes, Docker Compose, and pushing images to Docker Hub. Every command I ran has been practiced, tested, and the output/result is documented as a report inside this repo.


About This Repo

I started learning Docker by actually running every command myself rather than just reading theory. For each topic, I created reports containing:


The command I ran
What it does
The output/result I got
Any issues faced and how I solved them (troubleshooting)



Topics Covered

1. Docker Basics


What is Docker & why we use it
Docker Architecture (Client, Daemon, Registry)
Installing Docker
Basic Docker commands (docker version, docker info, docker help)


2. Docker Images


What is a Docker Image
Pulling images (docker pull)
Listing images (docker images)
Building custom images (docker build)
Tagging images (docker tag)
Removing images (docker rmi)
Inspecting images (docker inspect)


3. Docker Containers


Creating & running containers (docker run)
Listing containers (docker ps, docker ps -a)
Starting/Stopping/Restarting containers
Removing containers (docker rm)
Executing commands inside containers (docker exec)
Viewing container logs (docker logs)
Attaching to a running container (docker attach)


4. Dockerfile


Writing a Dockerfile
Common instructions: FROM, RUN, COPY, ADD, WORKDIR, CMD, ENTRYPOINT, EXPOSE, ENV
Building an image from Dockerfile
Best practices for writing efficient Dockerfiles


5. Docker Volumes


Why we need volumes (data persistence)
Creating volumes (docker volume create)
Listing & inspecting volumes
Mounting volumes to containers
Bind mounts vs Named volumes
Removing volumes


6. Docker Networking


Default Docker networks (bridge, host, none)
Creating custom networks (docker network create)
Connecting containers to a network
Inspecting networks
Container-to-container communication


7. Docker Compose


What is Docker Compose & why we use it
Writing a docker-compose.yml file
Key sections: services, volumes, networks, ports, environment
Running multi-container apps (docker-compose up, docker-compose down)
Scaling services
Viewing logs of Compose services


8. Docker Hub


Creating a Docker Hub account
Logging in via CLI (docker login)
Tagging an image for Docker Hub
Pushing an image (docker push)
Pulling images from Docker Hub (docker pull)


9. Troubleshooting


Common errors and their fixes
Debugging container issues (docker logs, docker inspect, docker exec)
Port conflicts
Permission issues
Cleaning up unused resources (docker system prune)



Key Commands Cheat Sheet

CategoryCommandCheck Docker versiondocker versionPull an imagedocker pull <image>List imagesdocker imagesRun a containerdocker run -d -p 8080:80 --name mycontainer <image>List containersdocker ps -aStop a containerdocker stop <container_id>Remove a containerdocker rm <container_id>Build image from Dockerfiledocker build -t myapp:v1 .Create a volumedocker volume create myvolumeCreate a networkdocker network create mynetworkRun Composedocker-compose up -dStop Composedocker-compose downLogin to Docker Hubdocker loginPush imagedocker push username/myapp:v1


Purpose of This Repo

This repo is basically my personal Docker practice log — a proof that I didn't just read Docker theory but actually ran every single command, faced real errors, fixed them, and documented the process step by step. It can also serve as a quick reference guide for anyone learning Docker from scratch.