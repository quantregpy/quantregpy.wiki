In order to successfully contribute to quantregpy, you will need the following:

1. anaconda
2. Fortran compiler (If working on fortran)
3. LAPACK (If working on fortran)

If you do not desire to work with fortran, there is a small hack to allow you to develop without compiling from source.

1. pip install quantregpy
2. find where on your machine the package was installed, then copy `_fortran.*.pyd` into your development directory as `<Repo Folder>/quantregpy/_fortran.*.pyd`. If you are developing on windows, you will also have to copy the .libs folder (from the same directory as `_fortran.*.pyd`, and to the same directory).

If you do desire to work with fortran, build the binaries using `python setup.py bdist`, and copy the files as described above.