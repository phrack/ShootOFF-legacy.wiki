ShootOFF packages can be created for Windows and Mac. Packages make a version of ShootOFF trivial to run by packaging everything you need to run into a single zip. To create a package using [PyInstall](http://www.pyinstaller.org/) use the following instructions:

1. Install PyInstaller (normal python setup.py install, but you will also need to install pywin32 on Windows: http://www.lfd.uci.edu/~gohlke/pythonlibs/#pywin32)
1. Clone shootoff and change to the cloned directory
1. Run: pyinstaller shootoff.spec (Note "spec", not "py".... py will build it but will not work; it will overwrite the working .spec file)
1. The resulting build, which you can zip for download, will be in the "dist" directory