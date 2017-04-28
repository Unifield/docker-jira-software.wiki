How to make a new version of this container.

1. Have docker installed on your local machine: [install Docker on Ubuntu](https://docs.docker.com/engine/installation/linux/ubuntu/)
1. Use git to clone this repository to your local machine: `git@github.com:Unifield/docker-jira-software.git`
1. Edit Dockerfile to change the version of the base container (in the FROM line). Find the available versions [here](https://hub.docker.com/r/cptactionhank/atlassian-jira/tags/)
1. Use `docker build -t unifield/atlassian-jira-software:7.2.7` to build it (change the version number to match the one you are working on)
1. Get an account on [Docker Hub](https://hub.docker.com/).  Ask Jeff to hook up your account to the [Unifield organization](https://hub.docker.com/r/unifield/).
1. Use `docker push unifield/atlassian-jira-software:7.2.7` to push it to the Docker Hub (change the version number to match the one you are working on).
1. Use `git add Dockerfile`, `git commit`, and `git push origin master` to check your change in to Github.