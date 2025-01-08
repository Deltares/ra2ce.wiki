# Docker and cloud

In this section we explore the multiple possibilities regarding 'cloud running'. For such purpose we have documentation covering two different concepts:

- Setting up infrastructure.
   - Building a docker container.
   - Installation and deployment of cloud services.
- Using "cloud services" for specific purposes.
   - Using existing docker images (locally / cloud).
   - Running `ra2ce` on different cloud services.
   - Guidelines to set up and run from scratch a cloud service:
      - Known 'use cases' such as setting up and using cloud services for a hackathon,
      - building of a docker container,
      - installation and deployment of cloud services,
      - running `ra2ce` on different cloud services.

## Setting up infrastructure

At the moment, the `ra2ce` "cloud" infrastructure consists of three main components:

- Amazon web services [s3](https://deltares.awsapps.com/).
   - Stores data.
   - Runs docker components through Kubernetes
- Kubernetes.
   - Creates and runs the `ra2ce` docker images in containers.
   - Runs custom scripts in the related containers.
- Argo.
   - "Orchestrates" how a workflow will be run in the s3 using kubernetes.
   - Workflows are `*.yml` files describing the node types and resources to use at each step of a cloud run.

### Infrastructure deployment

Refer to the following pages for more information on how to deploy the previous aforementioned infrastructures.

- [Kubernetes deployment](https://github.com/Deltares/ra2ce/wiki/Kubernetes-deployment),
- [Argo deployment](https://github.com/Deltares/ra2ce/wiki/Argo-deployment)

## Using cloud services

A variety of different cloud services are available to run ra2ce "on the cloud", both internal and external to Deltares facilities. Here we list the ones we have tested and therefore can provide (certain) support.

Available cloud services:

- Ra2ce S3 (Amazon web services, aws).
  - Allows to run docker containers by using kubernetes.
  - Allows to store data to use in the containers.
- Deltares docker harbor.
  - Allows to push and pull ra2ce docker images.

### Cloud services guidelines

In this subsection you can find user guidelines on how to use all of the aforementioned services:

- [Docker User Guide](https://github.com/Deltares/ra2ce/wiki/Docker-User-Guide)
- [Deltares harbor](https://github.com/Deltares/ra2ce/wiki/Deltares-Harbor)
- [Deltares HPC](https://github.com/Deltares/ra2ce/wiki/Deltares-HPC)
- [Hackathon User Guide](https://github.com/Deltares/ra2ce/wiki/Hackathon-User-Guide)

