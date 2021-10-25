* Windows host
    * Install [Python3](https://www.python.org/downloads/).  
      When installing, enable "Add Python 3.xx to PATH" check box to investigate the PATH.
    * Install [Git](http://git-scm.com/download/win)
    * Install [GNU Arm Embedded Toolchain](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads) and set the install directory to PATH.  For example, the path is like "C:\Program Files (x86)\GNU Tools Arm Embedded\9 2019-q4-major".
    * Install [MSYS2](https://www.msys2.org/).  
    When the installation is done, "MSYS2 MinGW 64 bit" will run.
    * Run "pacman -Syu"
        ```
        $ pacman -Syu
        ```
    * Close "MSYS2 MinGW 64 bit" to complete installation.
    * Run "MSYS2 MSYS" from start menu and run "pacman -Su" and install development tools.
        ```
        $ pacman -Su
        $ pacman -S --needed base-devel mingw-w64-x86_64-toolchain
        ```
    * Close "MSYS2 MSYS" and run "MSYS2 MinGW 64 bit"
    * Install vim editor and edit .bash_profile to add python path, git path and Arm compiler path.
        ```
        $ pacman vim
        $ vim .bash_profile
        ```
        Add following path setting according to your installed tools version and your folder name.
        ```
        PATH="/c/Program Files (x86)/GNU Tools Arm Embedded/9 2019-q4-major/bin":"${PATH}"
        PATH="/c/Users/xxxxx/AppData/Local/Programs/Git/mingw64/bin":"${PATH}"
		PATH="/c/Users/xxxxx/AppData/Local/Prorams/Python/Python310":"${PATH}"
        PATH="/c/Users/xxxxx/AppData/Local/Programs/Python/Python310/Scripts":"${PATH}"
        ```
    * Close "MSYS2 MinGW 64 bit" and run again.
    * Make a clone of ra-development-v1.14 branch in local PC.
        ```
        $ git clone https://github.com/renesas/micropython.git -b ra-development-v1.14
        ```
    * Update submodules:
        ```
        $ cd micropython
        $ git submodule update --init
        ```
    <!--- In case of v1.14
    * Change PROG definition in mpy-cross/Makefile:
        from
        ```
        PROG = mpy-cross
        ```
        to
        ```
        PROG = mpy-cross.exe
        ```
    --->
    * Build mpy-cross.exe:
        ```
        $ make -C mpy-cross
        ```
    * Build MicroPython for RA:
        ```
        $ cd ports/ra
        $ ./build_all_boards.sh
        ```
        or
        ```
        $ cd ports/ra
        $ ./build_ra4m1_clicker.sh
        $ ./build_ra4m1_ek.sh
        $ ./build_ra4w1_ek.sh
        $ ./build_ra6m1_ek.sh
        $ ./build_ra6m2_ek.sh
        ```
    * Hex files of MicroPython for RA are generated in the following fodler in ports/ra.  You can program this firmware.hex to the target board.
        ```
        build-RA4M1_CLICKER/firmware.hex
        build-RA4M1_EK/firmware.hex
        build-RA4W1_EK/firmware.hex
        build-RA6M1_EK/firmware.hex
        build-RA6M2_EK/firmware.hex
        ```