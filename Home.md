Welcome to the multicomplexapp wiki!

Dockerrun.aws.json - More information on multi container docker can be found on this.
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_docker_v2config.html
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_docker_ecstutorial.html
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_docker.html


# **FAQs**
* In multicontainer docker every image runs inside a container, and container is given a hostname. So when we run using docker-compose file or dockerrun.aws.json file we provide come name to the container and that name becomes the hostname, so that name is being referred in nginx upstream default.conf file.
* Any request coming in "/", redirect it to client upstream and client upstream should redirect it to server with hostname client.
* You can see how redis and postgres hostnames gets referred in docker-compose file in worker and api services

* How it finds that only nginx is accessible and not others like client and api
* Since for only nginx the container port is mapped to host port and for client and api, they are internal ports of the container, they are not mapped to host port so they can not be accessed from outside only though nginx

