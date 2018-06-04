This was tested for a 64-bit Python installation on Windows Server 2012 but it should be similar for other modern Windows versions.

## Install MinGW64
1. Download MinGW64. I used [this pre-built version](https://sourceforge.net/projects/mingwbuilds/files/host-windows/releases/4.8.1/64-bit/threads-posix/seh/).
2. Unzip MinGW64 to a directory with no spaces e.g. `C:\mingw64\`
3. Add the `bin\` directory to your PATH
4. Verify that running `where gcc.exe` in a command prompt prints your MinGW64 installation first. Re-arrange your PATH if not

## Compile with MinGW
1. Install `libpython` (`conda install libpython` or `pip install libpython`)
2. Run `python setup.py build_ext --compiler=mingw32` to verify it builds and double check it uses your installation of MinGW64. You can ignore the warnings but make sure it creates a directory called `build\lib.blah` with some `.pyd` files inside

## Install
Run `pip install .` to add the compiled libraries to your current environment