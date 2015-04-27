MedV4 is linked with static runtime - make sure other libraries are also compiled with static runtime (DCMTK, GLEW).

Cg Toolkit:

* [download installer](https://developer.nvidia.com/cg-toolkit-download)

DCMTK:

* [download sources](http://dicom.offis.de/dcmtk.php.en)

GLEW:

* [download sources](http://glew.sourceforge.net/)

QT5:

* [download installer or sources](http://qt-project.org/downloads) - you need to download/build version with OpenGL (not with ANGLE which is default)

BOOST:

* unzip
* execute bootstrap.bat
* From boost root directory execute these commands which build and install 32 and 64 bit version of boost libraries:

`b2 -j10 --prefix=D:\Libs\Boost64 --build-dir=D:\Libs\tmp\Boost64Build\ `
`link=static threading=multi address-model=64 variant=debug,release runtime-link=shared,static install`

`b2 -j10 --prefix=D:\Libs\Boost32 --build-dir=D:\Libs\tmp\Boost32Build\ `
`link=static threading=multi address-model=32 variant=debug,release runtime-link=shared,static install`

* parameter `-j` specifies number of processes which will be used
* `--prefix` is installation directory
* `--build-dir` is used as tmp dir
* you can specify compiler by setting toolset (ie. `toolset=msvc-10.0`)
