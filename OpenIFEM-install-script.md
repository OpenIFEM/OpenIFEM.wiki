# Installation Script for OpenIFEM

This installation script sets up the OpenIFEM environment along with its dependencies. Please ensure you read the guide before running this script

```bash
#!/bin/bash
set -x

# Flag to rebuild dependencies
rebuild_dependencies=0

# Rebuild dependencies if set to 1
if test $rebuild_dependencies -eq 1; then
    DIR=OpenIFEM-dependencies

    # Remove existing directory if it exists
    if [ -d "$DIR" ]; then
        echo "$DIR directory exists... will be removed"
        /bin/rm -rf $DIR
    fi

    # Create new dependencies directory
    mkdir OpenIFEM-dependencies
fi

cd OpenIFEM-dependencies

# Flags to control the build of specific components
do_petsc=0
do_p4est=0
do_metis=0
do_dealii=0

# Build PETSc
if test $do_petsc -eq 1 ; then
    DIR=petsc-3.15.3
    if [ -d "$DIR" ]; then
        echo "$DIR directory exists... will be removed"
        /bin/rm -rf $DIR
    fi
    tar -xvf ../petsc-3.15.3.tar.gz
    cd petsc-3.15.3
    export PETSC_DIR=`pwd`
    export PETSC_ARCH=x86_64

    ./config/configure.py --with-shared=1 \
                          --with-mpi=1 \
                          --download-hypre=1
    make -j 4
    cd ..
fi

# Build p4est
if test $do_p4est -eq 1 ; then
    DIR=p4est-2.2
    if [ -d "$DIR" ]; then
      echo "$DIR directory exists... will be removed"
      /bin/rm -rf $DIR
    fi
    tar -xvf ../p4est-2.2.tar.gz
    cd p4est-2.2
    ./configure --enable-mpi --prefix=$HOME/local
    make -j 4
    make install
    cd ..
fi

# Build METIS
if test $do_metis -eq 1 ; then
    DIR=metis-5.1.0
    if [ -d "$DIR" ]; then
      echo "$DIR directory exists... will be removed"
      /bin/rm -rf $DIR
    fi
    tar -xvf ../metis-5.1.0.tar.gz
    cd metis-5.1.0
    make config cc=gcc
    make -j 4
    cd ..
fi

# Build DEAL-II
if test $do_dealii -eq 1 ; then
    DIR=deallii-9.3.1
    if [ -d "$DIR" ]; then
      echo "$DIR directory exists... will be removed"
      /bin/rm -rf $DIR
    fi
    tar -xvf ../dealii-9.3.1.tar.gz
    mkdir build_dealii
    cd build_dealii

    cmake ../dealii-9.3.1 \
      -DBUILD_SHARED_LIBS=ON \
      -DCMAKE_BUILD_TYPE=Release \
      -DDEAL_II_WITH_LAPACK=ON \
      -DDEAL_II_WITH_MPI=ON \
      -DDEAL_II_WITH_P4EST=ON \
      -DP4EST_DIR=../p4est-2.2/local \
      -DDEAL_II_WITH_PETSC=ON \
      -DPETSC_ARCH=x86_64 \
      -DPETSC_DIR=../petsc-3.15.3 \
      -DDEAL_II_WITH_METIS=ON \
      -DMETIS_DIR=../metis-5.1.0 \
      -DCMAKE_INSTALL_PREFIX=$HOME/local

    make -j 4
    make install
    cd ..
fi

# Final steps for OpenIFEM setup
cd ..
DIR=OpenIFEM

# Remove existing OpenIFEM directory if it exists
if [ -d "$DIR" ]; then
    echo "$DIR directory exists... will be removed"
    /bin/rm -rf $DIR
fi

# Set up new OpenIFEM directories and clone from GitHub
mkdir OpenIFEM
cd OpenIFEM
mkdir OpenIFEM-source
cd OpenIFEM-source
git init
git clone https://github.com/OpenIFEM/OpenIFEM.git
cd ..
mkdir OpenIFEM-build
cd OpenIFEM-build
cmake ../OpenIFEM-source/OpenIFEM -DDEAL_II_DIR=../../../OpenIFEM-dependencies
make -j 4
