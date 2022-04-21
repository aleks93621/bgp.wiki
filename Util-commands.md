### connect to a docker container
`docker exec -it NAME_OF_CONTAINER sh`

### list active container
`docker ps`

### list docker images
`docker image list`

### delete all docker images
`docker rmi -f $(docker images -q)`