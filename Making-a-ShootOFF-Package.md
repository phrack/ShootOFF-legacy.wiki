ShootOFF packages can be created for Windows and Mac. Packages make a version of ShootOFF trivial to run by packaging everything you need to run into a single zip. To create a package using [PyInstaller](http://www.pyinstaller.org/) use the following instructions:

1. Install PyInstaller (normal python setup.py install, but you will also need to install pywin32 on Windows: http://www.lfd.uci.edu/~gohlke/pythonlibs/#pywin32)
1. Ensure [UPX](http://upx.sourceforge.net/) is installed and in the path if you want to compress binaries.
1. Clone shootoff and change to the cloned directory
1. Run: pyinstaller package.spec
1. The resulting build, which you can zip for download, will be in the "dist" directory