### Teamcity Configuration

#### Teamcity Server (https://hub.docker.com/r/jetbrains/teamcity-server/)

Pull Docker image:

`sudo docker pull jetbrains/teamcity-server`

Run Docker container:

`sudo docker run -it --name teamcity-server -v /Users/jlin/teamcity/data:/data/teamcity_server/datadir -v /Users/jlin/teamcity/logs:/data/teamcity_server/logs -p 8111:8111 jetbrains/teamcity-server`

The command runs a server docker container, binds data directory, logs directory and port.

**Upgrade Teamcity Server**

* Execute the Pull Docker Image command.
* Stop the currently running teamcity server container.
* Remove the stopped teamcity server container. 
* Execute the Run Docker Container command. 

#### Teamcity Agent (https://hub.docker.com/r/jetbrains/teamcity-agent/)

Pull Docker image:

`sudo docker pull jetbrains/teamcity-agent`

Run Docker container with Docker daemon enabled:

`sudo docker run -it -e SERVER_URL="192.168.2.244:8111" -v /Users/jlin/teamcity-agent/conf:/data/teamcity_agent/conf -v docker_volumes:/var/lib/docker --privileged -e DOCKER_IN_DOCKER=start --name teamcity-agent jetbrains/teamcity-agent`

The commands run an agent docker container and binds the conf directory. 

Note: when the agent is connected to the server, it is unauthorized. It is necessary to go into the Unauthorized
tab under Agents to authorize it.   