This chapter explores the setting up of your local machine to run `ra2ce` in a typical "hackathon" case.
Our hackathons usually consist of workflows as:

- Data collection.
- Overlaying hazard(s) based on the data collection.
- Running `ra2ce` analysis based on the "n" overlayed hazard network(s).
- Collecting results (post-processing).

Some examples can be found in the [hackathon sessions](https://deltares.github.io/ra2ce/examples/hackathon_sessions.html) documentation.

Based on the personal notes of [Matthias Hauth](mailto:matthias.hauth@deltares.nl) we will present here how to:

1. Manually publish a docker image,
    1. Build and run a docker image locally,
    2. Push said image to the [[Deltares Harbor|Deltares-Harbor]].
2. Publish a docker image via TeamCity.
3. Use [[argo|Argo-deployment]] to run workflows in the [[s3 (via kubernetes)|kubernetes-deployment]].

Alternatively, you may skip steps 1 and 2 and instead create a docker image via teamcity using a feature branch.

Keep in mind this documentation could contain information already present in the [[setting up infrastructure subsection|docker-and-cloud#setting-up-infrastructure]].

# Manually publish a docker image

## Build and run a docker image

### Prerequisites

- Have docker desktop installed and the application open (check [[docker user guide (installation)|docker-user-guide#installation]]). 
- Have the `ra2ce` repository checked out in your machine (check how to install `ra2ce` in [development mode|getting-started#installation-for-contributors].
- Run a command line using said check-out as your working directory.

### Steps

First, lets bump the local `ra2ce` version (assume we work based on a `v0.9.2` `ra2ce` checkout) so we can track whether our image has been correctly built later on.

```bash
$ cz bump --devrelease 0 --increment patch
    bump: version 0.9.2 → 0.9.3.dev0
    tag to create: v0.9.3
    increment detected: PATCH
```
> [!WARNING]
> This creates a local tag, which you don't need to push (and it's best not to).
    
We can build a docker image based on the docker file located in the repo

```bash
cd ra2ce 
docker build -t ra2ce:latest . 
docker images        (this returns a list of all images available.) 
docker run -it ra2ce:latest /bin/bash       (adapt IMAGE_ID) 
```
 
The command line looks like: `(ra2ce_env) 4780e47b2a88:/ra2ce_src~$`, and you can navigate it by using `cd` and `ls` (it's a Linux container).
`ra2ce` should be installed in the image and ready to be used as a "package", you can verify its installation by simply running:
    
```bash
$ docker run -it ra2ce:latest python -c "import ra2ce; print(ra2ce.__version__)"
0.9.3.dev1
```

## Push a docker image

### Prerequisites

- Have rights to publish on the registry (check the section [[Deltares Harbor (access permissions)|Deltares-Harbor#access-permissions]]).

### Steps

- We (re)build the image with the correct registry prefix.
    ```bash
    cd ra2ce 
    Docker build -t containers.deltares.nl/gfs/ra2ce/ra2ce:user_test .
    ```  
    
> [!NOTE]
> registry_name/gfs/project_name/container_name:tag_name
 
- You can check again whether the image is correctly built with any of the following commands: 

    ```bash
    docker run -it containers.deltares.nl/gfs/ra2ce/ra2ce:user_test 
    docker run -it containers.deltares.nl/gfs/ra2ce/ra2ce:user_test bash 
    docker run -it containers.deltares.nl/gfs/ra2ce/ra2ce:user_test python -c "import ra2ce; print(ra2ce.__version__)"
    ```

- Then push to the online registry: 

    ```bash
    docker push containers.deltares.nl/gfs/ra2ce/ra2ce:user_test 
    ```
 
# Publish a docker image via TeamCity

To avoid having to go through all the steps of the [previous section](#manually-publish-a-docker-image) we offer the possibility to run a TeamCity configuration that will do all of those steps automatically for us.

## Prerequisites

- Publish a new `ra2ce` [branch](https://github.com/Deltares/ra2ce/branches)
    - We recommend you having a short and clear branch name, check [branch name formatting](#branch-name-formatting).
    - TLDR: `hackathon/` branches get published automatically!
- Have access to `ra2ce` [TeamCity configuration](https://dpcbuild.deltares.nl/project/Ra2ce?mode=builds)

## Steps

1. Check if your published branch is picked up by the [Ra2ce - Continuous integration](https://dpcbuild.deltares.nl/project/Ra2ce_ContinuousIntegration?mode=builds) build.
2. Verify both [Run (all) tests](https://dpcbuild.deltares.nl/buildConfiguration/Ra2ce_Ra2ceContinuousIntegration_DockerTestRunAllTests?mode=branches) and [Build deliverables](https://dpcbuild.deltares.nl/buildConfiguration/Ra2ce_DockerTestBuildDeliverables?mode=branches)  are successful, otherwise fix the reported problems before proceeding to step 3.
3. Go to [Publish docker image [Deltares Harbor]](https://dpcbuild.deltares.nl/buildConfiguration/Ra2ce_Ra2ceContinuousIntegration_PublishDockerImageDeltaresHarbor?mode=branches).
    1. In the `<All branches>` dropdown, find and select your branch.
    2. Click on the "Deploy" button.
        - If you do not see or do not have access to it please contact a project admin or ask them to do so for you.
        - Alternatively check the [name formatting](#branch-name-formatting) tips
    3. The build should be queued, and after a while it will publish your docker image to `containers.deltares.nl/gfs/ra2ce:{the_formatted_name_of_your_branch}`

| ![publish_docker_image_tc_config](https://github.com/user-attachments/assets/17e844f2-f6fa-4a9d-a903-db660b3e859f) |
|-|
| Screenshot of TeamCity configuration for Publish docker image [Deltares Harbor]|

## Branch name formatting

> [!TIP]
> Branches under the `hackathon/` root will be automatically built, therefore no special rights are needed to publish it.

We automatically publish the branch by converting its name into lowercase and replacing the characters ` `, `/` and `-` with `_`. So `hackathon/2024-11-15` would be published as `containers.deltares.nl/gfs/ra2ce:hackathon_2024_11_15`.

We recommend therefore having clear short names. Otherwise your docker image could become unnecessarily long.

It is also prefferred having the first part of the branch `hackathon`in our case, describing the nature of the branch (other examples are `feat`, `fix`, `docs`) and the second part the concrete case being tackled.


# Use argo workflows

## Prerequisites

- Have [[kubectl installed|Docker-User-Guide#installation]].
- Have [[argo installed|Argo-deployment#local-installation]].
- Have aws installed (You can install and configure AWS CLI by following [the official user guidelines](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html))

## Steps

1. In `C:\Users\{you_username}\.aws`, modify `config`, so that: 

    ```ini
    [default] 
    region=eu-west-1 
    ```

2. Go to <https://deltares.awsapps.com/start/#/?tab=accounts> :
    - You will see the `RA2CE` aws project, click on it.
    - Select now `Access keys`, a pop-up will show
    - Copy the content of option 2, the `Copy` button will do it for you. It should be something like:
        ```ini
        [{a_series_of_numbers}_AWSPowerUserAccess]
        aws_access_key_id={an_access_key_id}
        aws_secret_access_key={a_secret_access_key}
        aws_session_token={a_session_token}
        ```

3. Now, go again to `C:\Users\{you_username}\.aws`, 
    - replace the `credentials` content with that of step 2,
    - replace the header so it only containts `default`,
    - the final content of `credentials` should be something as:
        ```ini
        [default]
        aws_access_key_id={an_access_key_id}
        aws_secret_access_key={a_secret_access_key}
        aws_session_token={a_session_token}
        ```

> [!warning]
> These credentials need to be refreshed EVERY 4 hours! 

4. We will now modify `C:\Users\{you_username}\.kube\config`
    ```bash
    aws eks --region eu-west-1 update-kubeconfig --name ra2ce-cluster 
    ```
> [!NOTE]
> `aws eks update-kubeconfig --region {region-code} --name {my-cluster}`
    
> [!WARNING]
> This step has not been entirely verified as for now we were not able to generate the required data in a 'clean' machine. Instead we copy & pasted the data in a machine where it was already properly configured.

5. Now we forward the kubernetes queue status to our local argo:
    ```bash
    kubectl -n argo port-forward service/argo-server 2746:2746 
    ```

6. It should now be possible to access your local argo in https://localhost:2746.
    - An authentication token will be required, you can request it via command line:
        ```bash
        argo auth token
        ```
    - Copy and paste it.
> [!NOTE]
> This authentication code expires within 15 minutes, you will have to refresh it multiple times.

    - If you don't want to do this you can always get the current status with:
        ```bash   
        kubectl get pods -n argo
        ```    
> [!NOTE]
> ``-n argo`` means namespace argo.

7. Submit a workflow
    - Navigate to the location of your `.yml` (or `.yaml`) workflow.
    - Ensure the workflow's namespace is set to `argo`, the `.yml` should start with something like:
        ```yml
        apiVersion: argoproj.io/v1alpha1
        kind: Workflow
        metadata:
            namespace: argo
        ```

    - Execute the following command
        ``` bash         
        kubectl create -f {your_workflow}.yml 
        ```

    - You can track the submitted workflow as described in steps 5 and 6.