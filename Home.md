Welcome to PhilanthropyU development!

##  Prerequisites
   * [make](https://www.gnu.org/software/make/)
   * [Docker](https://docs.docker.com/install/) 17.06 CE or later. You can use [this link](https://download.docker.com/) to download a package according to your machine or for ubuntu 16.04 use this [direct link](https://download.docker.com/linux/ubuntu/dists/xenial/pool/stable/amd64/docker-ce_17.06.2~ce-0~ubuntu_amd64.deb).
  * [docker-compose](https://docs.docker.com/compose/install/#install-compose)
## clone devstack
   * make a directory `Philu` at you desired place and navigate to this directory
   * inside `Philu` directory run `git clone git@github.com:philanthropy-u/devstack.git`
Then navigate to devstack `cd devstack`
## clone repositories
   * `make -f Makefile.philu dev.clone`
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


 


