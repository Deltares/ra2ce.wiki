Begining to contribute to a repository can be difficult. Hopefully this chapter will help you setting up your IDE to allow you to contribute in no time.

## Installation for contributors

### With Pixi

> [!Important]
> We no longer develop with conda + poetry. Follow these installation steps to understand how to keep working with __Pixi__.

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

8. __Extra:__ we can now easily switch between python versions, at least for testing, isntead of installing and selecting the `dev` environment you could install `testpy311`, `testpy312` or `testpy313` to run ra2ce under Python `3.11`, `3.12` or `3.13` respectively.

> [!NOTE]
> Do not hesitate to contact one of our project administrators if you encounter problems or have doubts on how to proceed.

### With docker development container

The current [ra2ce development container](containers.deltares.nl/gfs-dev/ra2ce), which is mostly aimed for testing via TeamCity, can also be used to avoid the manual installation of the [previous section](#with-pixi). However, we discourage from doing so as the IO operations when working on a mounted drive can reduce performance significally.