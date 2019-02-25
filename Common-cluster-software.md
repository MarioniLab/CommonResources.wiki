# Overview

The Marioni group has some common software available on the CRUK CI clusters, accessible at `/Users/jmlab`.
The aim is to prevent multiple users re-installing the same software and using up file space in their home directories.
The relevant commands can be made available by adding `/Users/jmlab/bin` to your `PATH` in your `.bash_profile`:

```sh
/home/jmlab/bin:$PATH
export PATH
```

# Using an updated GCC

The system version of GCC on the cluster is ancient (4.8.5) and lacks support for C++14 features.
`/Users/jmlab` provides access to a more recent GCC (6.5.0), with executables and shared libraries available in the `installed` subdirectory.
Use of the updated GCC requires specifying a number of flags in `./configure`, e.g.:

```sh
./configure CC=/home/jmlab/installed/bin/gcc \
    CXX=/home/jmlab/installed/bin/g++ \
    F77=/home/jmlab/installed/bin/gfortran \
    LDFLAGS="-Wl,-rpath=/home/jmlab/installed/lib64 -Wl,-rpath=/home/jmlab/installed/lib" \
    CXXFLAGS="-I/home/jmlab/installed/include/c++/6.5.0"
```

It is probably advisable to use the system GCC unless circumstances demand otherwise.

# Managing the R installation

Two versions of R are provided at any one time - **Bioc-release** and **Bioc-devel**. 
The latter is stable and should be used for day-to-day analysis, 
the former contains in-development versions of all packages for experimental features.

**Bioc-release** uses the current release version of R.
To compile:

1. Check out the repository for the latest release (e.g., `R-3-6-branch`):
    ```sh
    svn co https://svn.r-project.org/R/branches/R-[MAJOR]-[MINOR]-branch
    ```
2. Update the `release` softlink to point to this new directory (this avoids needing to modify other paths):
    ```sh
    ln -sf R-[MAJOR]-[MINOR]-branch release
    ```
3. Enter `release` and run `./tools/rsync-recommended` to download recommended packages.
4. Run `./configure` via the `README.md` instructions, which uses the updated GCC.
5. Run `make` to build the binaries.
6. It is also a good idea to forcibly update all packages in case the binary interfaces have changed:
    ```r
    # Open R while you're within the "release" directory.
    install.packages("BiocManager")
    BiocManager::install(list.files("library"))
    ```

The **Bioc-devel** version of R will either run on R-devel or the latest release version of R 
(see [here](https://bioconductor.org/developers/how-to/useDevel/) for more details).
If it runs on R-devel, then the same instructions above can be used, except:

- The repository should be checked out from `https://svn.r-project.org/R/trunk`.
- All uses of `release` should be replaced with `devel`.

If it runs on the latest release version of R, the same instructions can be used, except:

- All uses of `release` should be replaced with `devel`.
- The final install command should be preceded by `BiocManager::install(version="devel")`

# Unsupported file locking

For efficiency purposes, the Lustre filesystem at the CI does not support POSIX file locks.
**This will not change**, so don't ask the IT staff about it.
Rather, many applications will have options to disable the need for file locking, and these should be set as necessary.
For example, users of applications based on the HDF5 library should set:

```sh
# Add to .bash_profile
export HDF5_USE_FILE_LOCKING=FALSE
```

SQL-based applications can also be affected. 

# Shared library paths

One annoyance of the CI cluster is that the link-resolved absolute path of the home directory differs between the head and worker nodes.
Specifically, the head node contains soft links that mimic the path on the worker nodes, but in some circumstances, such links are resolved into paths that do not exist on the worker nodes.
This means that some binaries compiled on the head node (containing hard-coded absolute paths to shared libraries) will not run on the worker nodes.
Most obvious failures will occur for R packages dependent on _Rhtslib_ or _beachmat_, and can be fixed by forcing the compiler to not resolve soft links via:

```sh
export RHTSLIB_RPATH=/Users/jmlab/software/R/release/library/Rhtslib/usrlib
export BEACHMAT_RPATH=/Users/jmlab/software/R/release/library/beachmat/lib
```




