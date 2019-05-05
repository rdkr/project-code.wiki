Welcome to the Project Code wiki!

* [Trello](https://trello.com/b/FC8mke6j/project-code)

# Roadmap

The roadmap should be read downwards, with each row corresponding to new features, and each column corresponding to the area the feature covers. As the project progresses, each cell will be assigned a relevant Trello card to be worked on.

|| hosting | application | ci/cd | testing |
|-|-|-|-|-|
|1|[manually created droplet, SSH by IP address, cloud-init script to add ssh keys](https://trello.com/c/2RjErksX/3-set-up-a-digital-ocean-instance)|[hello world flask app, requirements.txt, Makefile](https://trello.com/c/VKZZxsfH/4-create-a-basic-web-app-with-flask)|||
|2|[+ running docker nginx hello world](https://trello.com/c/r9L4gRDi/7-install-docker-on-droplet)|[+ running in docker locally and Dockerhub build from master](https://trello.com/c/51os0Pi0/8-containerise-the-app)|[+ python linting](https://trello.com/c/JFRwYSRJ/9-add-code-and-comment-linting-for-python)||||
|3|+ accessible by domain name (web + ssh)|+ form with input to print back user input|+ merge request bot runs linting|||
|4|+ database on droplet|+ save URLs in mem and send redirect|||||
|5||+ persistent storage with database|+ build and deploy docker image on push to master|unit tests|
|6||||||

# Pull requests
- make sure the wiki is updated with any research and documentation and that you have good commit messages
- always squash and merge
- https://github.com/erlang/otp/wiki/writing-good-commit-messages
- explain _why_