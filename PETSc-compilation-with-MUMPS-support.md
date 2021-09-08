# Compilation instructions 

1. Download the latest version of PETSc source codes [here](https://www.mcs.anl.gov/petsc/download/index.html). Ensure that your system fulfills the pre-requisites [here](https://petsc.org/release/install/install_tutorial/#prerequisites)
2. Ensure that you have an installation of Python 3 in your system. Run `python --version` to retrieve the Python interpreter version.
3. Configure sources of PETSc and compile them. We used in particular the following set of commands. If we want to compile PETSc in release mode, then use `--with-debugging=0`.

    ```bash
    cd petsc-3.15.4
    export PETSC_DIR=`pwd`
    export PETSC_ARCH=x86_64       # or any other identifying text for your machine
    ./configure --with-cc=mpicc --with-cxx=mpicxx \
    --with-fc=mpif90 -with-blas-lapack-dir=$MKLROOT \
    --download-mumps --download-scalapack --download-parmetis \
    --download-metis --download-ptscotch --with-debugging \
    --with-x=0 --with-shared=1 --with-mpi=1 --with-64-bit-indices  
    make                           #  compile PETSc
     ```
**IMPORTANT NOTE**: Grab the values of the `PETSC_DIR` and `PETSC_ARCH` variables. They will be required later on. See [here](https://github.com/gridap/GridapDistributedPETScWrappers.jl#installation-usage-instructions) for more details.

# References 

* Installation instructions: https://petsc.org/release/install/
* PETSc-MUMPS interface documentation https://petsc.org/release/docs/manualpages/Mat/MATSOLVERMUMPS.html
* MUMPs documentation http://mumps.enseeiht.fr/doc/userguide_5.4.1.pdf
