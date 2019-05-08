## What is a Linux Container
* Linux containers are similar to virtual machines, however are not full independent machines. 

* Instead they are isolated processes that shared the same Linux kernel as the host operating system as well as libraries and files needed for execution. 

* This brings efficiency boosts and reduces storage/hardware costs. 
* Containers allow for microservice architecture, where complex applications are broken down into smaller composable pieces which work together. By doing this you can isolate each part of a service and also scale these parts up as needed rather than scaling the whole thing which may not be needed.
* A Common tool for creating and working with containers is Docker.

## Pros & Cons of using Containers
| Pros:                                                                                       | Cons:                                                                   |
|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| Allows for smaller teams to work on separate parts independently                            | Requires effective project management and oversight                     |
| Easier to test smaller programs and code is easier to understand                            | Well thought out roadmaps, delivery and testing processes are required. |
| Faster iteration and updates                                                                |                                                                         |
| Linked to the above, smaller code is easier to implement into continuous delivery pipelines |                                                                         |
| Scalability can be tailored for individual pieces                                           |                                                                         |