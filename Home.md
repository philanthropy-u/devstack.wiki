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

In-order to set variable permanently refer to this answer on [stackoverflow](https://askubuntu.com/a/643588). Using this method might require logging in again (or reboot) for the variables to set up or

* For Mac:
   
   * Open Terminal
   * Run `touch ~/.bash_profile; open ~/.bash_profile`
   * In TextEdit, add
      - ```export OPENEDX_RELEASE=ironwood.master```
      - ```export DEVSTACK_WORKSPACE=/path/to/philu```
   * Save the .bash_profile file and Quit (Command + Q) Text Edit.
   * Run source ~/.bash_profile


5. Execute `git clone git@github.com:philanthropy-u/devstack.git`
6. Execute `cd devstack`
8. Execute `make dev.clone`. This command will clone the following repositories in `philu`. Navigate back to `philu` and make sure you have these repositories available there:
    - [devstack](https://github.com/philanthropy-u/devstack.git)
    - [edx-platform](https://github.com/philanthropy-u/edx-platform.git)
    - [philu-edx-theme](https://github.com/philanthropy-u/philu-edx-theme.git)
    - [nodebb-theme-philu-community](https://github.com/philanthropy-u/nodebb-theme-philu-community.git)
    - [NodeBB](https://github.com/philanthropy-u/NodeBB)
    - [credentials](https://github.com/philanthropy-u/credentials.git)
    - [course-discovery](https://github.com/philanthropy-u/course-discovery.git)

> **NOTE**: Please pay attention, while cloning these repositories you might be asked for your github credentials a few times. If any of the repositories is missing, clone it manually inside the `philu` directory.

9. Starting at `philu`, navigate to `NodeBB` and create a directory `plugins` (`philu/NodeBB/plugins`) inside it.

10. Copy `plugin_clone.sh` and `link_cloned_plugins.sh` from devstack to `philu/NodeBB/plugins/` and execute `plugin_clone.sh`. This will clone the following repositories in `philu/NodeBB/plugins/`:
    - [nodebb-plugin-custom-join](https://github.com/philanthropy-u/nodebb-plugin-custom-join)
    - [nodebb-plugin-s3-uploads](https://github.com/philanthropy-u/nodebb-plugin-s3-uploads)
    - [nodebb-plugin-write-api](https://github.com/NodeBB/nodebb-plugin-write-api)
    - [nodebb-plugin-session-sharing](https://github.com/philanthropy-u/nodebb-plugin-session-sharing.git)
    - [nodebb-plugin-philu-badging](https://github.com/philanthropy-u/nodebb-plugin-philu-badging)

### Setting up the directories

1. Back at `philu`, make a new directory named `src`, and move `philu-edx-theme` to `philu/src`

This is what your directory structure should look like now:

| `philu` <br>
|---- `course-discovery` <br>
|---- `credentials` <br>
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

### Obtaining Docker Images

> **NOTE**: This step will download a few docker images from `philanthropyudev/philu` docker hub repository and will take a long time depending on your internet speed. 

1. Obtain credentials for the `philanthropyudev/philu` repo on Docker hub from a colleague
2. Execute `docker login` and provide the obtained username and password from step 1

> **NOTE**: If you get this [error](https://stackoverflow.com/questions/48957195/how-to-fix-docker-got-permission-denied-issue): `Post http://%2Fvar%2Frun%2Fdocker.sock/v1.40/auth: dial unix /var/run/docker.sock: connect: permission denied`, try executing `sudo chmod 666 /var/run/docker.sock`

3. Revert [this](https://github.com/philanthropy-u/edx-platform/pull/1210/files) PR in `philu/edx-platform`. Also, Comment following lines in `edx-platform/lms/djangoapps/commerce/migrations/0001_data__add_ecommerce_service_user.py`

`
dependencies = [
  ('onboarding', '0003_historicaluser'),
]
`

3A. Replace `('student', '0019_auto_20181221_0540')` to `('student', '0017_auto_20171219_0925')` in `edx-platform/common/djangoapps/student/migrations/0020_auto_20200618_0157.py`


4. Navigate to `philu/devstack`.
5. Run provision command: `make -f Makefile dev.provision.run`
6. Move to the next step if the provision runs successfully, otherwise seek immediate help from a colleague. 
7. Ask for the `config.json` file from a colleague and place it in `philu/NodeBB`.
8. Execute the following commands, maybe in parallel:
    - `make dev.up.lms`
    - `make dev.up.nodebb`
9. After the images have been pulled from the repo, docker will make a container out of these images and try to run it. 
10. Execute `make mongo-shell`
11. Inside the mongo-shell, execute `./restoredb.sh`, and `exit` out of the shell
12. Execute `make nodebb-shell`. Inside the shell navigate to `plugins` directory then run command `./link_cloned_plugins.sh`. Exit out of the shell.
13. Shut down the `nodebb` container (already running as a result of step 3) using `CTRL+C`
14. Execute `make dev.up.nodebb`
15. Execute `make dev.up.studio`
16. Insert the following in your host machines `/etc/hosts` file: `127.0.0.1  local.philanthropyu.org`

17. Make sure that the IP in lms, cms, and nodebb `extra_hosts` inside the `philu/devstack/docker-compose.yml` matches the result of this command

 `docker network inspect -f '{{with index .IPAM.Config 0}} {{json .Gateway}} {{end}}' devstack_default | tr -d '"'`

If it does not match, update the IP values against each of the `extra_hosts`

18. Congratulations! You now have the development environment all setup! If you encountered any error, please ask one of your colleague for help.

***

### PyCharm Integration

Follow [this](https://github.com/edx/devstack/blob/master/docs/pycharm_integration.rst#setup-django-support) link for PyCharm Integration