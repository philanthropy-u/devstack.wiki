Welcome to PhilanthropyU development!

##  Prerequisites
Devstack requires that the following are installed:
   * [make](https://www.gnu.org/software/make/): Use this [direct link](http://ftp.gnu.org/gnu/make/make-4.1.tar.gz)
   * [Docker](https://docs.docker.com/install/) (17.06 CE or later): For [Ubuntu 16.04](https://download.docker.com/linux/ubuntu/dists/xenial/pool/stable/amd64/docker-ce_17.06.2~ce-0~ubuntu_amd64.deb), or [find](https://download.docker.com/) the install package for your machine.
  * [docker-compose](https://docs.docker.com/compose/install/#install-compose)


## Clone Devstack
   1. Make a new directory `philu` at your desired location
 > `mkdir philu`
   2. Navigate to `philu`
 > `cd philu`
   3. Clone the `devstack` 
 > `git clone git@github.com:philanthropy-u/devstack.git`
   4. Navigate to `devstack`
 > `cd devstack`
   5. Switch to `philu.ironwood.2` branch
 > `git checkout philu.ironwood.2`


## Clone Repositories
   1. Navigate to `devstack` directory
   2. Execute this command to clone all the required repositories
 > `make -f Makefile.philu dev.clone`
    Now your `Philu` directory should contain the following direcotries
      - devstack
      - edx-platform
      - NodeBB
      - nodebb-theme-philu-community
      - philu-edx-theme



this will clone all repositories required for PhilU, stay in touch it might ask for github username and password
## Provision all services required for PhilU
   * checkout to `open-release/ironwood.master` branch in `edx-platform`.
   * `make -f Makefile.philu dev.provision.run` if the command fails with error > ERROR: Couldn't connect to Docker daemon at http+docker://localhost - is it running? then try with `sudo` or if you've tried with sudo try without it for more details [see the discussion on this issue](https://github.com/docker/compose/issues/4181).


 


