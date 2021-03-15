# Note:

If you have setup your devstack after "12 Feb 2020" then you don't have to setup the discovery and credentials.

# Pull the New Docker Image:
 To make sure you have the latest docker image `docker pull philanthropyudev/philu:edxapp`

**Note:** Your local commits on docker will be lost, when you will pull 

# Discovery Setup:
1. Clone Edx Discovery code in your project root directory
`git clone https://github.com/philanthropy-u/course-discovery.git`

2. cd devstack and run `./provision-discovery.sh` 

3. Run `dev.up.discovery` (get a latest pull of devstack)

4. visit `http://local.philanthropyu.org:18381/`

5. If you see this error `Error reading /edx/app/discovery/discovery/webpack-stats.json. Are you sure webpack has generated the file and the path is correct?`
* Goto discovery shell and hit `make static.dev`.
* If you get the error `Module build failed: Error: Cannot find module 'node-sass'`, hit `npm install --save-dev  --unsafe-perm node-sass` and repeat step 1




# Credentials Setup:

1. Clone Edx Credentials code in your project root directory
`git clone https://github.com/philanthropy-u/credentials.git`

2. cd devstack and run `./provision-credentials.sh` 

3. Run `dev.up.credentials` (get a latest pull of devstack)

4. visit `http://local.philanthropyu.org:18150/`

# Configurations for Discovery and Credentials:

1. Go to discovery-shell and run
` ./manage.py refresh_course_metadata`

2. Go to discovery admin and add a new program
[Programs table](https://i.ibb.co/xqCFcrx/screencapture-local-philanthropyu-org-18381-admin-course-metadata-program-add-2020-02-11-17-03-01.png) 

3. Run Discovery and Go to this URL http://local.philanthropyu.org:18381/admin (user: edx , password: edx) and add new Partner or edit it if its already exists. add values as shown in this [image](https://i.ibb.co/HHHFxtp/screencapture-local-philanthropyu-org-18381-admin-core-partner-1-change-2020-02-12-12-14-50.png)

4. Run Credentials and Go to this URL http://local.philanthropyu.org:18150/admin/ (user: edx , password: edx) and add new site configuration as shown in this [image](https://i.ibb.co/8KvvtXD/screencapture-local-philanthropyu-org-18150-admin-core-siteconfiguration-1-change-2020-02-12-12-20-0.png)
* If you get webpack error, when viewing user credentials (certificate). Goto credentials shell and run `make static`

5. Now add new Program certificate configuration as shown in this [image](https://i.ibb.co/MSzQRSQ/screencapture-local-philanthropyu-org-18150-admin-credentials-programcertificate-1-change-2020-02-12-12-21-55.png) 

# For Creating Certificate Manually:
1: Go to http://local.philanthropyu.org:18150/admin/

2: Fill the values as shown in this [image](https://i.ibb.co/R6StvjW/screencapture-local-philanthropyu-org-18150-admin-credentials-usercredential-1-change-2020-02-12-16-09-34-1.png) 

3: Go to http://local.philanthropyu.org:18150/api-docs/ and click on API /api/v2/credentials/ and click on try out button on response body check the  "certificate_url" key and paste the value on your browser url.

# LMS admin

1. Got to [admin-site](http://local.philanthropyu.org:18000/admin/auth/user/) and search user `discovery_worker` and edit it
2. Goto Groups section and select `API Access Request Approvers`
3. Repeat the first two steps for `credentials_worker`

Setup clients:

1. Setup client for credentials_worker as shown in [image](https://i.ibb.co/ZHSmrMM/Screenshot-2021-03-11-at-5-02-31-PM.png)
2. Setup client for discovery_worker as shown in [image](https://i.ibb.co/882zgJm/Screenshot-2021-03-11-at-5-02-50-PM.png)

# Errors and solution:
**Error 1**

```
ConnectionError at /admin/credentials/programcertificate/add/
HTTPConnectionPool(host='local.philanthropyu.org', port=18381): Max retries exceeded with url: /api/v1/programs/376c8f16-7807-4562-af76-e45430130e96/ (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7fb34f7d60b8>: Failed to establish a new connection: [Errno 111] Connection refused',))
```

**Steps to solution:**

Make sure that the IP of extra_hosts in lms, cms, and nodebb, discovery & credentials inside the `philu/devstack/docker-compose.yml` matches the result of this command

```
docker network inspect -f '{{with index .IPAM.Config 0}} {{json .Gateway}} {{end}}' devstack_default | tr -d '"'
```

extra_hosts will look like

```
    extra_hosts:
      - local.philanthropyu.org:*.*.*.*
```

**Error 2**
