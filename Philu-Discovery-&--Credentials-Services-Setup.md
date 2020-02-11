# Discovery Setup:

1: Open the file name **Makefile** located in devstack folder and Add the below line.

`dev.up.discovery:
	bash -c 'docker-compose -f docker-compose.yml -f docker-compose-host.yml up -d mysql elasticsearch memcached discovery'`

2: Run `dev.up.discovery`.

3: Clone Edx Discovery code in your project root directory.

`git clone https://github.com/edx/course-discovery.git`

Note: if the course-discovery folder is already there then first delete it and then run the above command.

`git checkout open-release/ironwood.master`


4: Then `cd devstack` and run `make dev.up.discovery`

5: Run `make discovery-shell`
6: Run `python -m venv venvs`

   `source venvs/bin/activate`

7: Run `pip install -r requirements.txt`

8: Run `python manage.py migrate`

9: Run `npm install --save-dev  --unsafe-perm node-sass`
 
10: Run `./node_modules/.bin/webpack --config webpack.config.js --watch`
11: visit `http://0.0.0.0:18381/`

# Credentials Setup:

1: Open the file name **Makefile** located in devstack folder and Add the below line.

`dev.up.credentials:
	bash -c 'docker-compose -f docker-compose.yml -f docker-compose-host.yml up -d  credentials'`

2: Run `dev.up.credentials`.

3: Clone Edx Credentials code in your project root directory.

`git clone https://github.com/edx/credentials.git`

Note: if the credentials folder is already there then first delete it and then run the above command.

`git checkout open-release/ironwood.master`

4: Then `cd devstack` and run `make dev.up.credentials`

5: Run `make credentials-shell`
6: Run `python -m venv venvs`

   `source venvs/bin/activate`

7: Run `pip install -r requirements.txt`

8: Run `python manage.py migrate`

9: Run `make dev.up.credentials`



# Changes in DevStack:
1: Go to lms-shell

2: nano ../lms.env.json
![](https://i.ibb.co/XyXZMSJ/Screen-Shot-2020-02-11-at-4-41-56-PM.png)

