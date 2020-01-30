# Discovery Setup:

1: Open the file name **Makefile** located in devstack folder and Add the below line.

`dev.up.discovery:
	bash -c 'docker-compose -f docker-compose.yml -f docker-compose-host.yml up -d mysql elasticsearch memcached discovery'`

2: Run `dev.up.discovery`.

3: Clone Edx Discovery code in your project root directory.

`git clone https://github.com/edx/course-discovery.git`

Note: if the course-discovery folder is already there then first delete it and then run the above command.

4: Then `cd devstack` and run `make dev.up.discovery`

