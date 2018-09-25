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

### Generate the image
```
docker build -f direct.Dockerfile .
```

Generate the image with a specific name
```
docker build -f direct.Dockerfile -t rails_onedocway .
```

### clear/purge images
```
docker images purge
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
If you created the web server following this example.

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

### Debugging errors for your Rails application within docker container

If you want to see logs for your Rails app you need to ssh to the right web server and show the logs within /log folder in my case I can do that with the following:

ssh to my server which is called `moviedb_web_1` 
```
docker exec -it moviedb_web_1 sh
```

Then I can list all the logs with:
```
tail -f log/*.log
```

And I can see any error happening there, for eg: before seting up ElasticSearch
```
I, [2018-09-25T16:27:00.475026 #6]  INFO -- : Started GET "/movies?utf8=%E2%9C%93&q=" for 172.17.0.1 at 2018-09-25 16:27:00 +0000
I, [2018-09-25T16:27:00.476475 #6]  INFO -- : Processing by MoviesController#index as HTML
I, [2018-09-25T16:27:00.476549 #6]  INFO -- :   Parameters: {"utf8"=>"✓", "q"=>""}
D, [2018-09-25T16:27:00.492594 #6] DEBUG -- :   Movie Search (15.2ms) {index: "movies", type: "movie", body: {query: {multi_match: {query: nil, type: "best_fields", fields: ["name^9", "synopsis^8", "year", "language^7", "country", "genres.name", "crews.name^10"], operator: "and"}}, aggs: {crew_aggregation: {nested: {path: "crews"}, aggs: {id_and_name: {terms: {script: "doc['crews.id'].value + '|' + doc['crews.name'].value", size: 15}}}}, genre_aggregation: {nested: {path: "genres"}, aggs: {id_and_name: {terms: {script: "doc['genres.id'].value + '|' + doc['genres.name'].value", size: 15}}}}}, filter: {bool: {must: []}}}}
I, [2018-09-25T16:27:00.492771 #6]  INFO -- : Completed 500 Internal Server Error in 16ms (ActiveRecord: 0.0ms | Elasticsearch: 15.2ms)
F, [2018-09-25T16:27:00.493413 #6] FATAL -- :
Faraday::ConnectionFailed (Failed to open TCP connection to elasticsearch:9200 (getaddrinfo: Name does not resolve)):
```

it's super simple!!!


### Running our redis server
```
docker run --name redis -d redis
```

After that we should have our redis server running `docker ps`
```
CONTAINER ID        IMAGE               COMMAND                  CREATED                  STATUS              PORTS                    NAMES
a4d7e2c202b9        redis               "docker-entrypoint.s…"   Less than a second ago   Up 3 seconds        6379/tcp                 redis
```

now we need to link the redis server to our main web server, for that reason we need to stop it, remove it and start it again linking this redis server


As I didn't make any changes I'm going to restart it:
```
docker stop moviedb_web_1
docker rm moviedb_web_1
```

Let's create it again:
```
docker run -d --name moviedb_web_1 --env-file=.env.prod --link postgres:postgres --link redis:redis -p 4000:4000 moviedb sh bin/web
```

And also we need to start our worker:
```
docker run -d --name moviedb_web_worker_1 --env-file=.env.prod --link postgres:postgres --link redis:redis  moviedb sh bin/worker
```

yaay it is there:
```
CONTAINER ID        IMAGE               COMMAND                  CREATED                  STATUS              PORTS                    NAMES
150ba1e913ac        moviedb             "sh bin/worker"          Less than a second ago   Up 1 second                                  moviedb_web_worker_1
```

Everything working just fine at this point
http://recordit.co/CS3GBGTMw6