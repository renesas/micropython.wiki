* Windows host
    * Install [MSYS2](https://www.msys2.org/).
    * Install [GNU Arm Embedded Toolchain](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads) and set the install directory to PATH.
    * Make a clone of ra-development-v1.14 branch in local PC.
    * Update submodules:
        ```DOS.bat
        git submodule update --init --recursive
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
        make -C mpy-cross
        ```
    * Build MicroPython for RA:
        ```
        cd ports/ra
        ./build_all_boards.sh
        ```
        or
        ```
        cd ports/ra
        ./build_ra4m1_clicker.sh
        ./build_ra4m1_ek.sh
        ./build_ra4w1_ek.sh
        ./build_ra6m1_ek.sh
        ./build_ra6m2_ek.sh
        ```
    * Hex files of MicroPython for RA are generated in the following fodler in ports/ra.  You can program this firmware.hex to the target board.
        ```
        build-RA4M1_CLICKER/firmware.hex
        build-RA4M1_EK/firmware.hex
        build-RA4W1_EK/firmware.hex
        build-RA6M1_EK/firmware.hex
        build-RA6M2_EK/firmware.hex
        ```