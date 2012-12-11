# ==Download==
Download the source from the Git repository http://github.com/CBCL/GURLS

# ==Installation==
## ===Installing GURLS===
GURLS is a pure Matlab library and has no specific dependencies on external libraries, made exception for the stats toolbox.
Once the compressed archive has been downloaded on your machine, 
you need to save it in the desired `PACKAGE_ROOT`.
Then open MATLAB and execute:

>> run('PACKAGE_ROOT/gurls/utils/gurls_install.m');

This will add all the important directories to your path. 
Run savepath if you want the installation to be permanent.


===Installing GURLS++===

In the following we assume the the source code of GURLS++ is located at `$GURLS_ROOT`.

====Installing GURLS++ on Linux====
Below we describe how to build and install GURLS++ on Ubuntu (tested on Ubuntu 10.04). For other distributions, the same packages must be installed with the distribution-specific method.
1. Install the cmake build system (www.cmake.org/)

`	$ sudo apt-get install cmake`

2. Install your favourite Blas/Lapack implementation.
  Currently we support:
* ATLAS: http://math-atlas.sourceforge.net;
* AMD's ACML: http://developer.amd.com/libraries/acml;
* Intel's MKL: http://software.intel.com/en-us/articles/intel-mkl;
* Netlib's reference implementation: http://www.netlib.org/blas and http://www.netlib.org/lapack/. As an example, to install Netlib's Blas and Lapack run the following command:

`	$ sudo apt-get install libblas-dev libblas3gf liblapack3gf`

3. Install Boost's libraries date_time and serialization

`	$ sudo apt-get install libboost-serialization1.40.0 
	libboost-serialization1.40-dev 
	libboost-date-time1.40.0 libboost-date-time1.40-dev`

4. To link against some Blas and Lapack implementations you may need a fortran compiler e.g. for Netlib's Blas and Lapack:

`	$ sudo apt-get install gfortran`

5. Create a build directory (e.g. "build") for GURLS++

`	$ cd $GURLS_ROOT`

`	$ mkdir build`

6. Run cmake into the build directory

`	$ cd build`

`	$ ccmake ..`

  The last command will show the CMake interface, which must be used to set the values of some variables used for building and installing GURLS++.
  See the section **Configuring GURLS++** below for more information on these variables and how to set them to appropriate values.
7. Start GURLS++ building

`	$ make`

8. Install GURLS++ to the path defined at configuration time

`	$ make install`

====Installing GURLS++ on Windows====

Below we describe how to build and install GURLS++ on Windows with Visual Studio (tested with VS Express 2010 on Windows 7 and with VS Express 2008 on Windows Vista).

1. Install the CMake build system downloading the installer from http://cmake.org/cmake/resources/software.html.
2. Install your favourite Blas/Lapack implementation. 
  Currently we support:
* ATLAS: http://math-atlas.sourceforge.net;
* AMD's ACML: http://developer.amd.com/libraries/acml;
* Intel's MKL: http://software.intel.com/en-us/articles/intel-mkl.
  Under Windows ACML is probably the easiest choice, since they provide the library binaries for free.
3. Install Boost's date_time and serialization libraries following the instructions on Boost's website: http://www.boost.org/doc/libs/1_50_0/more/getting_started/windows.html.
4. Create a build directory (e.g. `$GURLS_ROOT/build`) for GURLS++.
5. Run the CMake GUI.
  You will have to set the source directory to the root directory holding GURLS++ source code, and the build directory to the directory created at the previous step.
  After pressing the configure button, you have to set the values of some variables used for building and installing GURLS++.
  See the section **Configuring GURLS++** below for more information on these variables and how to set them to appropriate values.
  After having configured the build options, press the generate button to create the solution file.
6. Build GURLS++ by opening and building the solution under Visual Studio.
7. Install GURLS++ by explicitely building the install project included in the solution (it is not automatically built when building the solution).

====Configuring GURLS++====

The configuration step is carried out using CMake.

Using the command-line interface you will be presented with a textual menu, where you can change the values of some variables and configure the building settings accordingly.

1. At the beginning no variable is set, and a message `EMPTY CACHE` is shown.
2. Press `[c]` for 'configure', and CMake will try to determine the correct values for all variables, such as the location of required libraries.
3. If CMake does not find some required library, an error message will be displayed. In this case press `[e]` to exit help and go to the main screen.
4. In the main screen you may change a number of variables. Most of them can be left unchanged, but some must be set to appropriate values. The following are the variables whose values should be checked:
  * `BLAS_LAPACK_IMPLEMENTATION`. Allows user to specify an implementation of the Blas/Lapack routines.
    Available choices are: `ACML`, `ATLAS`, `MKL`, `NETLIB` (under linux).
    Depending on the choice you make, CMake will try to find the libraries in standard locations in the system.
    Normally this process should run fine, however, in case the libraries have been installed in some non-standard directory, you may have to manually specify their location.
 * `USE_BINARY_ARCHIVES`. If set to ON, all data structures in GURLS are stored in binary (rather than text) files, saving storage space and time.
 * `BUILD_DEMO and BUILD_TEST`. These two options enable the building of the demo and test programs. You may need to enable the latter if you are interested in expanding GURLS++. If so,  the directory for `BUILD_TEST` has to coincide with the directory that will be used to perform tests
 * `CMAKE_INSTALL_PREFIX`. This is the path where the library will be installed to.
5. Once all variables have been set, press `[c]` again, and CMake will check the settings. As in step (3), if something is wrong an error message will be displayed and you will have to go back to the main screen to tweak the configuration.
6. When the settings are correct, the option to 'generate' the files required for the actual build will appear. Press `[g]`. CMake will generate the files and exit.

After the build files (e.g. the Makefile under Linux) have been generated, you can proceed as explained above.

The same procedure outlined above is used when using the GUI of CMake, e.g. under Windows or Mac.

==Hello World==
===Hello World in GURLS===
Have a look, and run gurls_helloworld.m in the 'demo' subdirectory.
Below we describe the demo in details.

We first have to load the training data

`>> load('data/quickanddirty_traindata;') `

and train the classifier

`>> [opt] = gurls_train(Xtr,ytr);`

now we load the test data

`>> load('data/quickanddirty_testdata');`

then we predict the labels for the test set and asses prediction accuracy

`>> [yhat,acc] = gurls_test(Xte,yte,opt);`

===Hello World in GURLS++===
Have a look, and run helloworld.cpp in the 'demo' subdirectory.
Below we describe the salient parts of demo in details.
First we have to load the training data

`     Xtr = readFile<T>("../data/Xtr.txt");
     ytr = readFile<T>("../data/ytr_onecolumn.txt");`

and  the test data

`     Xte = readFile<T>("../data/Xte.txt");
     yte = readFile<T>("../data/yte_onecolumn.txt");`

then we train the classifer

`     GurlsOptionsList* opt = gurls_train(*Xtr, *ytr);`

finally we predict the labels for the test set and asses prediction accuracy

`     gurls_test(*Xte, *yte, *opt);` 

==License==
GURLS is distributed under the BSD license. This means that it is free for 
both academic and commercial use. If you are going to use GURLS in your scientific work, please cite the toolbox, the main website and the paper:

 Tacchetti, A., P. Mallapragada, M. Santoro, and L. Rosasco
 _GURLS: a Toolbox for Large Scale Multiclass Learning,_
 presented at  Workshop: "Big Learning: Algorithms, Systems, and Tools for Learning at Scale" at NIPS 2011, December 16-17 2011, Sierra Nevada, Spain.
