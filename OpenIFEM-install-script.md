set -x

rebuild_dependencies=0

if test $rebuild_dependencies -eq 1; then
DIR=OpenIFEM-dependencies

  if [ -d "$DIR" ]; then
        echo "$DIR directory exists... will be removed"
        /bin/rm -rf $DIR
  fi


mkdir OpenIFEM-dependencies
fi

cd OpenIFEM-dependencies


do_petsc=0
do_p4est=0
do_metis=0
do_dealii=0

# PETSC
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

# P4EST
if test $do_p4est -eq 1 ; then
    DIR=p4est-2.2
    if [ -d "$DIR" ]; then
      echo "$DIR directory exists... will be removed"
      /bin/rm -rf $DIR
    fi
    tar -xvf ../p4est-2.2.tar.gz
    cd p4est-2.2
    ./configure --enable-mpi
    make -j 4
    make install
    cd ..
fi

# METIS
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

# DEAL-II

if test $do_dealii -eq 1 ; then
    DIR=deallii-9.3.1
    if [ -d "$DIR" ]; then
      echo "$DIR directory exists... will be removed"
      /bin/rm -rf $DIR
    fi
    tar -xvf ../dealii-9.3.1.tar.gz
    mkdir build_dealii
    cd build_dealii

    #in build_dealii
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
      -DMETIS_DIR=../metis-5.1.0
  
    make -j 4
    make install
    cd ..
fi


cd ..

DIR=OpenIFEM

  if [ -d "$DIR" ]; then
        echo "$DIR directory exists... will be removed"
        /bin/rm -rf $DIR
  fi

mkdir OpenIFEM
cd OpenIFEM

mkdir OpenIFEM-source
cd OpenIFEM-source

git init
git clone https://github.com/OpenIFEM/OpenIFEM.git

cd ..

mkdir OpenIFEM-build

cd OpenIFEM-build

cmake ../OpenIFEM-source/OpenIFEM -DDEAL_II_DIR=../../../OpenIFEM-dependencies/build_dealii

make -j 4
