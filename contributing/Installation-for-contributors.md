> [!Important]
> We no longer develop with `conda + poetry`. Follow these installation steps to understand how to keep working with [__Pixi__](#with-a-pixi-distribution).

> [!NOTE]
> Do not hesitate to contact one of our project administrators if you encounter problems or have doubts on how to proceed.

Beginning to contribute to a repository can be difficult. Hopefully this chapter will help you setting up your IDE to allow you to contribute in no time.

## With a Python distribution

If you feel like you do not want to [develop with Pixi](#with-a-pixi-distribution) you should still be able to do so under a 'vanilla' python distribution, hopefully these steps will help you:

1. [Download](https://www.python.org/downloads/) one of the latest python versions (at the moment of writing our highest supported version is [Python 3.13](https://www.python.org/downloads/release/python-31312/))
    - For documentation purposes we will assume you installed the distribution under `C:\python313\`

2. Clone the [ra2ce repository](https://github.com/Deltares/ra2ce.git) in your preferred local direcotry (we will use as example `D:\repos\ra2ce`).

3. Navigate via command line to the checkout:
    ```bash
    cd <to the main repository RA2CE folder>
    ```
4. You can now install it with pip as an editable package:
    ```bash
    pip install -e .
    ```
6. In your IDE has selecte the `dev` environment as your Python interpreter.
    - In VS Code: 
        - Open the python selector with `CTRL+SHIFT+P -> Select Python Interpreter`
        - Look for the version we just installed ( `C:\python313\`) it will be similar to: `Python 3.13.12 C:\python313\\python.exe`

7. You should now be able to develop, test and debug `ra2ce`. 


## With a Pixi distribution

1. Download and install the latest [Pixi](https://pixi.prefix.dev/latest/installation/) distribution.

2. Clone the [ra2ce repository](https://github.com/Deltares/ra2ce.git) in your preferred local direcotry (we will use as example `D:\repos\ra2ce`).

3. Navigate via command line to the checkout:
    ```bash
    cd <to the main repository RA2CE folder>
    ```
4. You can now install the pixi dev environment:
    ```bash
    pixi install -e dev
    ```
5. A new (hidden) folder will be created: `.pixi\envs\dev`

6. In your IDE has selecte the `dev` environment as your Python interpreter.
    - In VS Code: 
        - Open the python selector with `CTRL+SHIFT+P -> Select Python Interpreter`
        - Look for the prefix we just created ( `.pixi\envs\dev`) it will be similar to: `Python 3.13.12 (dev) .\pixi\envs\dev\python.exe`

7. You should now be able to develop, test and debug `ra2ce`. 

> [!NOTE]
> We can now easily switch between python versions, at least for testing, instead of installing and selecting the `dev` environment you could install `testpy311`, `testpy312` or `testpy313` to run ra2ce under Python `3.11`, `3.12` or `3.13` respectively.

## With docker development container

The current [ra2ce development container](containers.deltares.nl/gfs-dev/ra2ce), which is mostly aimed for testing via TeamCity, can also be used to avoid the manual installation of the [previous section](#with-a-pixi-distribution). 

However, we discourage from doing so as the IO operations when working on a mounted drive can reduce performance significally.

In addition, this container is only accessible to Deltares employees.