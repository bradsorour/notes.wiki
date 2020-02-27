
## Docker containers

To stop all containers:

`$ docker stop $(docker ps -a -q)`

To remove all containers:

`$ docker rm $(docker ps -a -q)`

To remove all stopped containers:

`$ docker container prune`