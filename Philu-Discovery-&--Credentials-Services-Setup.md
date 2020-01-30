# Discovery Setup:

1: Open the file name **Makefile** located in devstack folder and Add the below line.

`dev.up.discovery:
	bash -c 'docker-compose -f docker-compose.yml -f docker-compose-host.yml up -d mysql elasticsearch memcached discovery'`

2: Run `dev.up.discovery`.

3: Clone Edx Discovery code in your project root directory.

`git clone https://github.com/edx/course-discovery.git`

Note: if the course-discovery folder is already there then first delete it and then run the above command.

4: Then `cd devstack` and run `make dev.up.discovery`

5: Run `make discovery-shell`
6: Run `python -m venv venvs`
7: Run `pip install -r requirements.txt`
8: Run `npm install --save-dev  --unsafe-perm node-sass` 
9: Run `./node_modules/.bin/webpack --config webpack.config.js --watch`
10: visit `http://0.0.0.0:18381/`


