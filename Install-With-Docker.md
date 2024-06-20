# Docker Install
Docker allows the OpenIFEM software to be containerized, so that installation is easier and works across different operating systems without needed to install any dependencies of OpenIFEM. Use this guide if you are running into issues installing OpenIFEM directly onto your computer. 

## Prerequisites
- First, install docker on your computer. This can be docker desktop (easier, but more than needed), but only docker engine is required. The instructions to install docker engine or docker desktop can be found [here](https://docs.docker.com/engine/install/). 
- Ensure docker engine is running. You can do this by running `docker image list` in the terminal/command prompt. If you get an error along the lines of "Cannot connect to the Docker daemon" start docker engine either through docker desktop or starting the docker service through the command line. 
- Install [Paraview](https://www.paraview.org/) in order to view the simulations you generate. 
- Understand general linux commands, as the software will be on a docker image running linux (Ubuntu). 

## Install
- Once docker is installed and running, run `docker run --name openifem-dev -it draco257/openifem`. This will pull the latest image of OpenIFEM from docker hub and, once pulled, enter an interactive terminal of a built OpenIFEM using ubuntu. The image will require about 4.5 GB of storage. 

## Directory Structure
Here are the important (not all) directories you will be dealing with inside the interactive terminal
```
/home/myuser/OpenIFEM-stuff
└── OpenIFEM                       # Contains sub-directories of source code and build files
    ├── OpenIFEM-build             # Contains all the build files: where tests are run
    |   └── tests                  # Where all the files recognized by Paraview are generated (in their respective sub-folders)
    |       └── example_test_build # Contains all the .pvd, .vtu, etc. files for Paraview for a specific test case that ran
    └── OpenIFEM-source            # Where the folder for the source code is stored
        └── OpenIFEM               # Contains the source code for OpenIFEM
            └── tests              # Contains the folders for different individual tests' parameters
                └── example_test   # Contains the .prm and .cpp files that control the outcome of the simulation for a specific test case
```

## Usage
- Once you have pulled the image and started the container with `docker run ...` you can exit at any time by typing `exit` in the interactive terminal. Whenever you want to access the container again, assuming docker engine is running, you can start the container with `docker start -a -i openifem-dev`. 
- While in the interactive terminal, navigate to the `OpenIFEM-build` directory in order to run tests. To run a test, first find the name of the test you want to run by navigating to `OpenIFEM-build/tests` and copying the relevant test folder's name. Then, in `OpenIFEM-build`, run `ctest -R <name of test> -V`, replacing <name of test> with the actual name of the test you want to run. If successful, this will generate files recognized by paraview in `OpenIFEM-build/tests/<name of test>`. In order to view the simulation that was generated, first `exit` the docker container. Then, in a regular terminal, run `docker cp openifem-dev:/home/myuser/OpenIFEM-stuff/OpenIFEM/OpenIFEM-build/tests/<name of test> /PATH/ON/LOCAL/MACHINE`, replacing `/PATH/ON/LOCAL/MACHINE` with your desired directory on your computer to which you want to store the simulation output files. Then, in Paraview, open the .pvd file(s) that were generated and are now on your local drive. You only need to open the .pvd files, as they handle all the other files (e.g. .vtu). Refer to the [Paraview Docs](https://docs.paraview.org/en/latest/) for help using Paraview. 
- To edit the simulation parameters of a test, navigate to `OpenIFEM-source/OpenIFEM/tests/<name of test>` and modify the .prm file as needed with `nano <name of test>.prm` (you can install your preferred text editor in the container, such as vi, with `sudo apt-get install ...`. The sudo password for myuser is password). You can also edit things like dimensions by modifying the .cpp file inside the same folder. Remember to run `make -j 4` in `OpenIFEM-build` before running `ctest` if you edit any .cpp files. 
- Some important notes: To make sure only new files are generated when you run ctest after modifying simulation parameters, be sure to run `rm <path to build folder>/tests/<name of test>/*` to remove all currently existing files that may have previously been generated. If you need to save the current generated files, either copy them to a different directory in the container or to your local drive. Also, be sure to read the notes in the commit history to understand any changes needed to get things working, notably [this comment](https://github.com/OpenIFEM/OpenIFEM/commit/193ee95fc0ef85068f66d9d921f0620cd8d8e57f#comments). 