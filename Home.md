Welcome to PhilanthropyU development!

* Prerequisites
   * [make](https://www.gnu.org/software/make/)
   * [Docker](https://docs.docker.com/install/) 17.06 CE or later. You can use [this link](https://download.docker.com/) to download a package according to your machine or for ubuntu 16.04 use this [direct link](https://download.docker.com/linux/ubuntu/dists/xenial/pool/stable/amd64/docker-ce_17.06.2~ce-0~ubuntu_amd64.deb).
  * [docker-compose](https://docs.docker.com/compose/install/#install-compose)
* clone devstack
   * `git clone git@github.com:philanthropy-u/devstack.git`
Then navigate to devstack `cd devstack`
* clone repositories
   * `make -f Makefile.philu dev.clone`
this will clone all repositories required for PhilU, stay in touch it might ask for github username and password
* Provision all services required for PhilU
   * `make -f Makefile.philu dev.provision.run`

 


