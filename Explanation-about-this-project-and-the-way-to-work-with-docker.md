### This tutorial and practices are based on this incredible course about Docker for developers https://www.youtube.com/watch?v=2m6b8q1VbMw&list=PLjQo0sojbbxViGEbI_87SPXpb3neuVqDL&index=1 
### about this new course for docker

- we can use Kinematic for managing our images, and containers running and we can also download them.
- docker toolbox install for mac

In Kinematic you can easily search docker images and then you can open the three dots in order to see details for that image.
Let's now install a version example for ubuntu from console


in mode interactive for bash connection:
```
docker run -it ubuntu:xenial /bin/bash
```

if we look into kinematic this is what we could see:
https://cl.ly/bcd7c323e5b5

with 
```
docker ps
```

we can see our container running.

### Port and volume mapping - postgresql

After installing postgresql now we can see what's the internal port for pg and the one for the docker host which looks like this:
https://cl.ly/7156ddb57bd3

So now we are creating a new connection to pg commander to manage that pg in order to see that connection
I put
```
host: localhost
port: 32768 # the one shown in the kinematic image
user: postgres # default and without pass
```

now we can see the default databases
https://cl.ly/cd15fdc509cc


### name our postgress and run it as a daemon and link the container to the host machine to the same port and about the -v it's explained in the next parragraph
```
docker run -d --name cli_postgres -p 5432:5432 -v pg-data:/var/lib/postgresql/data postgres:latest
```

We are going to specify our volumes that info is included here in PGDATA section
https://cl.ly/7756caeb1f90

that's why we specified the -v

basically this is the organization for our setup
https://cl.ly/1e0c3f61769c

and this is how you see it
https://cl.ly/39099df2f7ce

NOTES: in case you are having troubles, you could for example run this one
```
docker run -d --name cli_postgres -p 5569:5432 -v pg-data:/var/lib/postgresql/data postgres:latest
```

which means you can access the localhost:5569 and that port makes reference to the port 5432 internally about postgresql so you can have the access to the database :)


### Now let's interact with the datbase for that container

```
docker exec -it cli_postgres /bin/sh
psql -U postgress
CREATE DATABASE our_db with owner postgres;
```

now we should see that database in our pg manager and the cool thing is that if we stop and remove that container and we create it again the database should be there.

### Work on the second layer directly with our docker container using the docker-machine

For managing linux virtual machines which is the second layer(virtualbox, boot2docker), everything about containers are in there.

### How to install on ubuntu docker
https://www.youtube.com/watch?v=I3X-EoTqdzY&index=5&list=PLjQo0sojbbxViGEbI_87SPXpb3neuVqDL

it's really good explain from scratch

### Using alpine ruby configuration pretty simple and the size is less than 500 mb
https://github.com/codemy/moviedb/blob/master/Dockerfile

I created a folder for the project moviedb called `moviedb_docker_project` `within projects/crowd`

and then create the postgresql container:
```
docker run -d -v pg-data:/var/lib/postgresql/data --name postgres postgres
```


In this project it uses the `bin` folder for using bin files and running services oh that really cool

As we run previously the postgres docker machine service and running now we can associate it and name it as moviedb_web_1 which is a really cool convention name
```
docker run -d --name moviedb_web_1 --env-file=.env.prod --link postgres:postgres -p 4000:4000 moviedb bin/web
```

### Elastic search

First thing is to search for the docker documentation in docker hub and it is this one
https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html

after that we can follow the instruction to run locally our service

### How to to run tasks in our docker image web server

How to access the web server console
```
docker exec -it moviedb_web_1 bundle exec rails console
```

Creating and running migrations
```
docker exec -it moviedb_web_1 bundle exec rake db:create
docker exec -it moviedb_web_1 bundle exec rake db:migrate
```

### If you want to access the web app just visit
If you created the webserver following this example.

if you run this:
```
docker ps
```

you should see this:
```
moviedb_docker_project → docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
0423ea6df2ed        moviedb             "bin/web"                3 days ago          Up 3 days           0.0.0.0:4000->4000/tcp   moviedb_web_1
```

that means you can access the web server in the port 4000

```
localhost:4000
```