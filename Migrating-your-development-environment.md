Every once in a while we upgrade Ra2ce's python version. We do this to guarantee the solution's security and maintainability, however it does have an effect in how our development environment is set up. In this page we will try to help contributors to move forward with their developments.

# Docker

If you are developing via docker containers then you only need to pull the latest development container from [Deltares' Harbor](containers.deltares.nl):

```bash
docker pull containers.deltares.nl/gfs-dev/ra2ce_dev:latest
```

This environment already contains the latest python version we support as well as the related required conda dependencies. You can now proceed with the regular poetry installation:

```bash
poetry install
```

# Miniforge (Conda)

Most contributors develop in Ra2ce with a conda environment. If this is your case then you will have to follow the next steps:

1. Remove the current environment, to avoid conflicts or not having the required dependencies (as the requested python version) we suggest to completely remove your environment. Aside from manually deleting the directory where the environment is located, you can do this via command line as follows:
    1. Check your environments: `conda env list`.
    2. With a prefix: `conda env remove -p {path of your environment prefix}`.
    3. (Or) With a name: `conda env remove -n {name of your environment}`.
2. Ensure your base installation of conda has the latest python packages.
3. Install ra2ce development environment.
4. Install ra2ce package.