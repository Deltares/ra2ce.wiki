Begining to contribute to a repository can be difficult. Hopefully this chapter will help you setting up your IDE to allow you to contribute in no time.

## Installation for contributors

### With a conda distribution

> [!IMPORTANT] 
>In compliance with Deltares open-source policy it is required to use either `miniforge` or `micromamba` as they both have conda-forge as the default package channel. If you wish to use another conda distribution please make sure the default channel is set to conda-forge to avoid issues with Deltares open-source policy.

- Install (or [[migrate|Migrating-your-development-environment#miniforge-conda]]) [miniforge](https://github.com/conda-forge/miniforge) / [micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html)
    - Ensure the `conda` command was added to your `PATH` environment variables to enable command line execution.

- clone the [ra2ce repository](https://github.com/Deltares/ra2ce.git) in your preffered local direcotry (we will use as example `D:\repos\ra2ce`).

- Navigate via command line to the checkout:
    ```bash
    cd <to the main repository RA2CE folder>
    ```
- Now create and activate the development environment:
    ```bash
    conda env create -f .config\environment.yml -p .env
    conda activate ra2ce_env
    ```
    > [!NOTE]
    > `-p .env` means that the environment will be created at the location `D:\repos\ra2ce\.env`.

- Proceed now to install the dependencies:
    ```bash
    poetry install
    ```
    > [!NOTE]
    > You should now be able to develop, test and debug `ra2ce`.

### With docker development container

The current [ra2ce development container](containers.deltares.nl/gfs-dev/ra2ce), which is mostly aimed for testing via TeamCity, can also be used to avoid the manual installation of the [previous section](#with-a-conda-distribution).

We are working on providing a development container for Visual Studio code  (currently testing the approach for [Koswat](https://github.com/Deltares/Koswat/tree/master/.devcontainer)), when ready this section will be updated.