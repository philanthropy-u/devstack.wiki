# Philu Devstack Setup

***

### Pre-requisites
1. [make](https://www.gnu.org/software/make/) use this [direct link](http://ftp.gnu.org/gnu/make/make-4.1.tar.gz) version 
2. [Docker](https://docs.docker.com/install/) 17.06 CE or later. You can use this [link](https://download.docker.com/) to download a package according to your machine or for ubuntu 16.04, or you can use this [direct link](https://download.docker.com/linux/ubuntu/dists/xenial/pool/stable/amd64/docker-ce_17.06.2~ce-0~ubuntu_amd64.deb).
3. [docker-compose](https://docs.docker.com/compose/install/#install-compose)

### Clone devstack
1. Make a directory `philu` at your desired place and navigate to this directory in terminal.
2. Set environment variable `OPENEDX_RELEASE=ironwood.master`
3. Set environment variable `DEVSTACK_WORKSPACE=/path/to/philu`
4. You can temporarily set environment variables using:
    - `export OPENEDX_RELEASE=ironwood.master`
    - `export DEVSTACK_WORKSPACE=/path/to/philu` 

In-order to set variable permanently refer to this answer on [stackoverflow](https://askubuntu.com/a/643588). Using this method requires logging in again (or reboot) for the variables to set up. 

5. Execute `git clone git@github.com:philanthropy-u/devstack.git`
6. Execute `cd devstack`
7. Execute `git checkout mabdullahz/philu_docker_setup`
8. Execute `make dev.clone`. This command will clone all the required repositories in `philu`. Navigate back to `philu` and make sure you have these repositories available there:
    - [edx-platform](https://github.com/philanthropy-u/edx-platform.git)
    - [philu-edx-theme](https://github.com/philanthropy-u/philu-edx-theme.git)
    - [nodebb-theme-philu-community](https://github.com/philanthropy-u/nodebb-theme-philu-community.git)
    - [nodebb-plugin-custom-join](https://github.com/philanthropy-u/nodebb-plugin-custom-join)
    - [nodebb-plugin-s3-uploads](https://github.com/philanthropy-u/nodebb-plugin-s3-uploads)
    - [nodebb-plugin-write-api](https://github.com/NodeBB/nodebb-plugin-write-api)
    - [nodebb-plugin-session-sharing](https://github.com/philanthropy-u/nodebb-plugin-session-sharing.git)
    - [nodebb-plugin-philu-badging](https://github.com/philanthropy-u/nodebb-plugin-philu-badging)
    - [NodeBB](https://github.com/philanthropy-u/NodeBB)

> **NOTE**: Please pay attention, while cloning these repositories you might be asked for your github credentials a few times. If any of the repositories is missing, clone it manually inside the `philu` directory.

9. Checkout the `**latest release branch**` (_release-v-2.2_ at the time of last edit) in the following repositories:
    - `edx-platform`
    - `philu-edx-theme`
    - `nodebb-theme-philu-community`

### Setting up the directories

1. Starting at `philu`, navigate to `NodeBB` and create a directory `plugins` (`philu/NodeBB/plugins`) inside it.
2. Copy all the cloned repositories in `philu` whose name start with `nodebb-*` to the newly created folder `philu/NodeBB/plugins`
3. Back at `philu`, make a new directory named `src`, and move `philu-edx-theme` to `philu/src`

This is what your directory structure should look like now:

| `philu` <br>
|---- `devstack` <br>
|---- `edx-platform` <br>
|---- `NodeBB` <br>
|-------- `plugins` <br>
|------------`nodebb-plugin-custom-join` <br>
|------------`nodebb-plugin-philu-badging` <br>
|------------`nodebb-plugin-s3-uploads` <br>
|------------`nodebb-plugin-session-sharing` <br>
|------------`nodebb-plugin-write-api` <br>
|------------`nodebb-theme-philu-community` <br>
|---- `src` <br>
|-------- `philu-edx-theme` <br>

### Linking NodeBB Theme/Plugins
1. Navigate to `philu/NodeBB/plugins`
2. Go to each directory (copy the {directory_name}) one by one and:
    - Execute `npm link`
    - Navigate back to `philu/NodeBB`
    - Execute `npm link {directory_name}`
    - Execute `./nodebb activate {directory_name}`
3. Go to step 2.

### Obtaining Docker Images

> **NOTE**: This step will download a few docker images from `philanthropyudev/philu` docker hub repository and will take a long time depending on your internet speed. 

1. Obtain credentials for the `philanthropyudev/philu` repo on Docker hub from a colleague
2. Execute `docker login` and provide the obtained username and password from step 1
2. Navigate to `philu/devstack`.
3. Execute the following commands, maybe in parallel:
    - `make dev.up.lms`
    - `make dev.up.nodebb`
4. After the images have been pulled from the repo, docker will make a container out of these images and try to run it. 
5. Execute `make mongo-shell`
6. Inside the mongo-shell, execute `./restoredb.sh`, and `exit` out of the shell
7. Shut down the `nodebb` container (already running as a result of step 3) using `CTRL+C`
8. Execute `make dev.up.nodebb`
9. Execute `make dev.up.studio`
10. Congratulations! You now have the development environment all setup! If you encountered any error, please ask one of your colleague for help.