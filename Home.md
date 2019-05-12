Welcome to the Project Code wiki!

* [Trello](https://trello.com/b/FC8mke6j/)

# Roadmap

The roadmap should be read downwards, with each column corresponding to areas of work, and each row corresponding to new features which are dependent on features in a higher row. Each cell contains one or more items which will be linked to a relevant Trello card once it has been planned.

|| hosting | application | ci/cd | testing |
|-|-|-|-|-|
|1|[manually created droplet, SSH by IP address, cloud-init script to add ssh keys](https://trello.com/c/2RjErksX/)|[hello world flask app, requirements.txt, Makefile](https://trello.com/c/VKZZxsfH/)|||
|2|[+ running docker nginx hello world](https://trello.com/c/r9L4gRDi/)|[+ running in docker locally and Dockerhub build from master](https://trello.com/c/51os0Pi0/), [+ parameterise flask config in Makefile](https://trello.com/c/ZDykUAjF/)|[+ python linting](https://trello.com/c/JFRwYSRJ/)||||
|3|[+ accessible by domain name (web + ssh)](https://trello.com/c/QBwXKxEN/)|[+ form with input to print back user input](https://trello.com/c/lpEDHy5r/https://trello.com/c/lpEDHy5r/)|+ merge request bot runs linting|||
|4|+ database on droplet|+ save URLs in cache and send redirect|||||
|5||+ persistent storage with database|+ build and deploy docker image on push to master|unit tests|
|6||||||

# Roles

* tech lead - responsible for the roadmap and the creation of tickets for each item. must approve all pull requests before they can be merged. responsible for maintaining the README and wiki home page with project details.
* developer - responsible for implementing and documenting the work described in tickets. should review all pull requests before they are merged. responsible for maintaining the README and Knowledge Base with technical details.

# Pull requests
- make sure the wiki is updated with any research and documentation and that you have good commit messages
- always squash and merge
- https://github.com/erlang/otp/wiki/writing-good-commit-messages
- explain _why_