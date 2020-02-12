# Note:
If you have setup your devstack after "12 Feb 2020" then you don't have to setup the discovery and credentials.

# Discovery Setup:
1. Clone Edx Discovery code in your project root directory
`git clone https://github.com/philanthropy-u/course-discovery.git`

2. cd devstack and run `./provision-discovery.sh` 

3. Run `dev.up.discovery`

4. visit `http://0.0.0.0:18381/`

# Credentials Setup:

1. Clone Edx Credentials code in your project root directory
`git clone https://github.com/philanthropy-u/credentials.git`

2. cd devstack and run `./provision-credentials.sh` 

3. Run `dev.up.credentials`

4. visit `http://0.0.0.0:18150/`

# Changes in DevStack:
1: Go to lms-shell

2: nano ../lms.env.json
![](https://i.ibb.co/XyXZMSJ/Screen-Shot-2020-02-11-at-4-41-56-PM.png)

3: After that go to discovery-shell and run
` ./manage.py refresh_course_metadata`

4: Go to discovery admin and add a new program
[Programs table](https://i.ibb.co/xqCFcrx/screencapture-local-philanthropyu-org-18381-admin-course-metadata-program-add-2020-02-11-17-03-01.png) 

5: Go to file course-discovery/course_discovery/settings/devstack.py
add this code [here](https://i.ibb.co/KFRD5gW/Screen-Shot-2020-02-12-at-12-10-24-PM.png)

` 'JWT_ISSUERS': [{
        "AUDIENCE": "lms-key",
        "ISSUER": "http://local.philanthropyu.org:18000/oauth2",
        "SECRET_KEY": "lms-secret"
    }],`

6: Run Discovery and Go to this URL http://local.philanthropyu.org:18381/admin (user: edx , password: edx) and add new Partner or edit it if its already exists. add values as shown in this [image](https://i.ibb.co/HHHFxtp/screencapture-local-philanthropyu-org-18381-admin-core-partner-1-change-2020-02-12-12-14-50.png)

7: Run Credentials and Go to this URL http://local.philanthropyu.org:18150/admin/ (user: edx , password: edx) and add new site configuration as shown in this [image](https://i.ibb.co/q9pYgjw/screencapture-local-philanthropyu-org-18150-admin-core-siteconfiguration-1-change-2020-02-12-12-20-02.png)

8: Now add new Program certificate configuration as shown in this [image](https://i.ibb.co/MSzQRSQ/screencapture-local-philanthropyu-org-18150-admin-credentials-programcertificate-1-change-2020-02-12-12-21-55.png) 

# For Creating Certificate Manually:
1: Go to http://local.philanthropyu.org:18150/admin/

2: Fill the values as shown in this [image](https://i.ibb.co/R6StvjW/screencapture-local-philanthropyu-org-18150-admin-credentials-usercredential-1-change-2020-02-12-16-09-34-1.png) 

3: Go to http://local.philanthropyu.org:18150/api-docs/ and click on API /api/v2/credentials/ and click on try out button on response body check the  "certificate_url" key and paste the value on your browser url.
