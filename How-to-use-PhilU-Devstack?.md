This guide assumes that you have the philu docker devstack all setup on your machine and are ready to start working.



### What are the different components of the `devstack`?
* The **LMS** is the learner-facing side of the platform, where learners can access and complete courses.
* The **CMS** or **Studio** is the side of the platform accessed through a browser by course administrators, instructors, and course authors. This is where you can create, design, and manage your courses.
* **NodeBB** is the community side of the platform, which is not a part of the original `devstack` and has been incorporated as a part of client requirement. This is where the user's interact in different course communities and teams.
* **mysql** and **mongo** are the databases used by all the above mentioned components to store and manipulate data.

### How to start/stop different components of the `devstack`?
This `devstack` is docker based. You can use different docker commands like `docker ps` and `docker images` to view the running containers and available images, respectively. But you do not have to write full commands to make containers from images yourself, these commands have already been made a part of the `devstack` and can be 
used using the `Make` utility. All these commands are meant to be run inside the `devstack` folder.

**`make dev.start.<component> {lms, studio, nodebb}`**: Starts the component in a headless state in the background.

**`make dev.up.<component> {lms, studio, nodebb}`**: Starts the component in a blocking state in a terminal, where you can view the system logs while using the component.

**`make dev.stop.<component> {lms, studio, nodebb}`**: Stops the component no matter if it is running in the headless or blocking state.

**`make <component>-shell {lms, studio, nodebb}`**: Invokes a shell inside the component's container where you can run commands.







 