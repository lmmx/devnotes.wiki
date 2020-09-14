If a Docker container is being hosted in the cloud, and you also run the container and make changes to its file system locally, it can be desirable to use the cloud container as 'storage' (I think?)

`docker ps` will list the processes of running docker containers with their `CONTAINER_ID`

[This](https://stackoverflow.com/questions/20813486/exploring-docker-containers-file-system) Q&A describes ways to "explore a docker container's file system"

- Snapshotting
- ssh
- `nsenter`

More simply, since `docker exec` was introduced, you can `docker exec <container> ls <dir path>`
(which seems preferable to creating a static image)