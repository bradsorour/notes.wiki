
## Docker containers

To stop all containers:

`$ docker stop $(docker ps -a -q)`

To remove all containers:

`$ docker rm $(docker ps -a -q)`

To remove all stopped containers:

`$ docker container prune`

### Remove dangling images

Docker provides a docker image prune command that can be used to remove dangled and unused images.
A dangling image is an image that is not tagged and is not used by any container. To remove dangling images type:

`$ docker image prune`