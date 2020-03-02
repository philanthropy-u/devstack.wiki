## I have made some changes in my container, how do I preserve those changes so that they are not reverted whenever the container is stopped/killed?

Let's take an example of the `edx.devstack.lms` container. Assume the you change something in the `lms.env.json` file and want to preserve those changes.

1. Execute `make lms-shell` (assuming that you have the `lms` container running).
2. Execute `vim ../lms.env.json` and make your required changes, saving them.
3. Exit out of the `lms-shell`.
4. Execute `docker images`. Here you should be able to see an image with repository `philanthropyudev/philu` and tag `edxapp`
5. Execute `docker ps`.
6. Find the container `edx.devstack.lms` and copy its `CONTAINER ID` and `IMAGE` properties.
7. Execute `docker commit -m="YOUR COMMIT MESSAGE" <CONTAINER ID> <IMAGE>`.
8. Execute `docker images` again. Notice that the previous image with `edxapp` tag now has the `<none>` tag. And there is an image on the top of the list with repository `philanthropyudev/philu` and tag `edxapp`.

You changes are now a part of the image that will be used to create the container. Now its time to recreate the container.

1. Execute `docker kill <CONTAINER ID>` (of the previously running container).
2. Execute `docker rm <CONTAINER ID>` (of the previously running container).
3. Now create the `lms` container again. This time, when it searches for the image with repository `philanthropyudev/philu` and tag `edxapp` as has been specified in our `docker-compose.yml` file, it will pick the latest committed image.

> NOTE: When you commit a container with the same repository and tag name, docker does not let you delete the parent image (the one which previously had the same tag but its tag is now `<none>`) unless you delete the child image first.