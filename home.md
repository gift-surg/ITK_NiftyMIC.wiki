# Clone ITK and Submodules
In order to get ITK and its required submodules run the following commands

* `git clone git@cmiclab.cs.ucl.ac.uk:mebner/ITK.git`
* `cd ITK/Modules/Remote`
* `git checkout dev`
* `git clone git@cmiclab.cs.ucl.ac.uk:mebner/SmoothingRecursiveYvvGaussianFilter.git`

# Compile ITK
Go back, i.e. out of the ITK root directory, to perform an out-of-source build
* `cd ../../../`
* `mkdir ITK-build_dev`
* `cd ITK-build_dev`

## Compilation on local hardware (tested on Mac)
Make sure that `NumPy` is installed. Then compile ITK -- including Python wrapping -- by running
* `cmake \
  -D CMAKE_BUILD_TYPE=Release \
  -D BUILD_TESTING=OFF \
  -D BUILD_EXAMPLES=OFF \
  -D BUILD_SHARED_LIBS=ON \
  -D ITK_WRAP_PYTHON=ON \
  -D ITK_LEGACY_SILENT=ON \
  -D ITK_WRAP_float=ON \
  -D ITK_WRAP_double=ON \
  -D ITK_WRAP_signed_char=ON \
  -D ITK_WRAP_signed_long=ON \
  -D ITK_WRAP_signed_short=ON \
  -D ITK_WRAP_unsigned_char=ON \
  -D ITK_WRAP_unsigned_long=ON \
  -D ITK_WRAP_unsigned_short=ON \
  -D ITK_WRAP_vector_float=ON \
  -D ITK_WRAP_vector_double=ON \
  -D ITK_WRAP_covariant_vector_double=ON \
  -D Module_ITKReview=ON \
  -D Module_SmoothingRecursiveYvvGaussianFilter=ON \
  -D Module_BridgeNumPy=ON \
  ../ITK/`
* `make -j8`

After running those commands (which can take about 3 hours -- at least on my machine), the path file of ITK needs to be set so that Python can access it

## Compilation on cluster (comic)
For the compilation on the cluster I used the `cmake` version 
* `/share/apps/cmake-3.6.2/bin/cmake`

and used in addition to the settings above

* `-D NUMPY_INCLUDE_DIR=/home/mebner/extern/lib/python2.7/site-packages/numpy/core/include \
    -D PYTHON_EXECUTABLE=/home/mebner/extern/bin/python2.7 \
    -D PYTHON_INCLUDE_DIR=/home/mebner/extern/include/python2.7 \
    -D PYTHON_LIBRARY=/home/mebner/extern/lib/libpython2.7.so \
    -D PY_SITE_PACKAGES_PATH=/home/mebner/extern/lib/python2.7/site-packages \`

whereby `python-2.7.12` was installed on the cluster as described below.

# Link files to Python
In case you use a virtual environment, activate it first. Then, run the following command to find the path directory Python searches:

* `SITEDIR=$(python -m site --user-site)`

Create the folder in case it does not already exist:

* `mkdir -p "$SITEDIR"`

Copy the path-file to ITK:

* `cp Wrapping/Generators/Python/WrapITK.pth $SITEDIR`

# WrapITK in Python
ITK should now be available in Python. Check it by opening IPython and importing ITK, i.e.


*  `ipython`
* `import itk`

After importing ITK, some warnings will pop up but they shall not worry you. I will fix that at some point. In case everything went fine without any error you are ready to go to use ITK within Python now.

# Notes
* In case you encounter problems during compilation on Mac with an error message stating that the MD5 hash regarding `Wrapping/Generators/CastXML/castxml-prefix/src/castxml-macosx.tar.gz`does not match the expected value, download the file from [here](https://www.dropbox.com/s/6oib0zpd1chx82e/castxml-macosx.tar.gz?dl=0) instead and replace it accordingly. For whatever reason, I have been having that problem for some time now when I compile for the first time again and could not get rid of it yet. On Linux, I haven't had that issue.
* Similarly, when you attempt to commit to the git-repository there might be an issue associated to KWStyle. In case that happens, copy the folders [KWStyle-build](https://www.dropbox.com/sh/ojsekl7w6yqbm84/AACeM3vs1i_3pmITkvK_QIgaa?dl=0) and [KWStyle-prefix](https://www.dropbox.com/sh/uhnd58zv3igjxtn/AADPxQkSInccENbT_GtXnFbqa?dl=0) to the build folder. 


# Additionally Useful Installations

## Python on cluster
To install Python on the cluster. E.g. run
* `wget https://www.python.org/ftp/python/2.7.12/Python-2.7.12.tgz
tar xf Python-2.7.12.tgz
cd Python-2.7.12
./configure --enable-shared --prefix=/home/mebner/extern/
make -j8
make install
cd ..
rm -rf Python-2.7.12*
`

That should have worked. But better check whether all files in the folders `bin/, lib/, include/, share/` are properly created in `/home/mebner/extern/`.

In `.bashrc` add the following lines
* `export PATH="/home/mebner/extern/bin:$PATH"
export LD_LIBRARY_PATH="/home/mebner/extern/lib:${LD_LIBRARY_PATH}"
export CPATH="$HOME/extern/include:${CPATH}"
export PYTHONPATH=/home/mebner/extern/lib/python2.7/site-packages:$PYTHONPATH
 `