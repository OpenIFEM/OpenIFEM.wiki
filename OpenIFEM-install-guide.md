# OpenIFEM Installation Guide

This guide provides detailed instructions for new users on how to download and build OpenIFEM along with all its dependencies. Due to variations across different platforms, please report any installation issues either on the GitHub "issue" section or by contacting support via email.

## Software Pre-requisites

Before installing OpenIFEM, ensure the following software and packages are installed on your system. It is generally recommended to use a package manager for these installations:

- **mpich or openmpi**
- **Python 3**
- **Fortran 90**
- **CMake**
- **BLAS/LAPACK**
- **Zlib**
- **MUMPS**: While MUMPS can be automatically installed during PETSC configuration with `--download-mumps=1`, some systems may block this due to firewall settings. In such cases, install MUMPS manually using your system's package manager.

## Installation Script

An installation script is provided to automatically configure and build OpenIFEM and its dependencies. Below are the dependencies compatible with OpenIFEM as of May 2023

- **PETSC version 3.15.3**
- **P4est version 2.2**
- **Metis 5.1.0**
- **Deal.II version 9.3.1** (9.4.1 is compatible with changes in pull request #50)
  

### Using the Installation Script

1. Install all prerequisites as listed above.
2. Download the installation script: `install.sh`
3. Read the instructions in the installation script and ensure all flags are set correctly.
4. Download all OpenIFEM dependencies (keep them as .tar.gz files).
5. Place the installation script and all OpenIFEM dependencies in the same directory.
6. Execute the script with administrative privileges:
   ```bash
   sudo bash install.sh
