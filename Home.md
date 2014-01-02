This project translates a program written in [UPC](http://upc-lang.org) (Unified Parallel C) program into the C language program.  It is built at the top of the [Clang UPC]( and is fully compatible with the [Berkeley UPC](http://upc.lbl.gov) translator.

Getting Started with UPC to C Translator
----------------------------------------
Clang based UPC to C translator is built at the top of the Clang UPC](

1. Installing Clang UPC to C Translator
---------------------------------------

### 1.1. Requirements

Clang UPC has been tested on Linux x64. Building it requires
[CMake](http://www.cmake.org/). (GNU Autotools is not supported) Please
see the [LLVM
documentation](http://llvm.org/docs/GettingStarted.html#requirements)
for a list of further system requirements.

### 1.2. Build and Install

1.  Get LLVM:

    `git clone git://github.com/Intrepid/llvm-upc.git llvm`

2.  Get Clang:

    `cd llvm/tools; git clone git://github.com/Intrepid/clang-upc.git clang`

3.  Configure Clang:

    `mkdir build; cd build; cmake path/to/llvm [options]`

    `build` is a directory that holds the intermediate build products.
    The build directory needs to be outside the llvm tree, but other
    than that, it’s arbitrary.

    Some configuration options: (These options can be set on the command
    line or by editing `CMakeCache.txt` either directly or with a tool
    such as `ccmake`.) See also the [LLVM
    documentation](http://llvm.org/docs/CMake.html#llvm-specific-variables)
    for more configration variables.

    1.  `-DCMAKE_INSTALL_PREFIX:PATH=`_`directory`_

        Sets the installation prefix. This follows the standard
        convention. Executables are placed in *`directory`*`/bin`,
        library files go in *`directory`*`/lib` and so on. The default
        is `/usr/local`

    2.  `-DCMAKE_BUILD_TYPE:=[Debug|Release]`

        Possible values are empty (no optimization, no debug info),
        `Debug` (No optimization, debug info), `Release` (optimization,
        no debug info), `RelWithDebInfo` (optimization, debug info),
        `MinSizeRel` (`-Os`, no debug info). Defaults to None.

    3.  `-DLLVM_TARGETS_TO_BUILD:=`*`semicolon-separated-list`*

        Specifies a list of architectures for which Clang will be able
        to generate code. Clang UPC only supports `X86` at present.
        Other targets supported by LLVM can be built, but they may or
        may not work. Defaults to `all`.

    4.  `-DLIBUPC_CONFIGURATIONS:=`_`semicolon-separated-list`_

        Controls the library variants that will be built. Each
        representation of UPC pointers requires a separate library.

         p 
        :   Indicates the packed representation. (default)
         s 
        :   Use the struct representation.
         f 
        :   Put the virtual address field last. (default)
         l 
        :   Put the virtual address field last.
         phase-thread-address 
        :   Specify the bits in the packed representation. (default
            20-10-34)

            Thus, `p;s;p-l-18-14-32` would build three library variants.
            `p` is the default, `s` is for `-fupc-pts=struct`, and
            `p-l-18-14-32` is for
            `-fupc-packed-bits=18,14,32 -fupc-pts-vaddr-order=last`.

        The default is to build 4 library variants, `p;s;p-l;s-l`,
        corresponding to `-fupc-pts=[packed|struct]` and
        `-fupc-pts-vaddr-order=[first|last]`.

    5.  `-DLIBUPC_ENABLE_LINK_SCRIPT:=TRUE|FALSE`

        Enable UPC's use of a custom linker script. This option must
        turned of for systems without the GNU LD (e.g. Mac OS X).

    6.  `-DCMAKE_C_COMPILER:=`_`C compiler path`_

        Specify the C compiler used by the build process.

    7.  `-DCMAKE_CXX_COMPILER:=`_`C++ compiler path`_

        Specify the C++ compiler used by the build process.
4.  Build clang:

    `make`

5.  Run the regression tests [Optional]

    `make check-all` or `make clang-test`

    `make check-all` runs the full regression test suite for Clang and
    LLVM. `make clang-test` runs the regression tests for Clang only. In
    either case, when the tests finish, it will show a summary of the
    results. There should be no unexpected failures.

6.  Install clang:

    `make install`

    Copies the executables, libraries, headers, and documentation for
    Clang into the location specified by `CMAKE_INSTALL_PREFIX`, which
    should have been set when configuring.

2. Running Clang
----------------

Clang UPC is invoked by the running the `clangupc` driver. `clangupc`
must be used for linking to get the UPC runtime (Just as `clang++` is
used for C++).

Clang UPC has a number of UPC specific options, in addition to [those
supported by
Clang](http://clang.llvm.org/docs/UsersManual.html#commandline).

* -fupc-threads-_N_
    Compiles under the static threads environment with N threads. N must
    be a positive decimal integer. Different values of this option are
    not binary compatible except that translation units compiled under
    the dynamic threads environment may be combined with translation
    units compiled under the static threads environment.
* -f[no-]upc-inline-lib 
    Enables inlining of the UPC runtime. Enabled by default at -O1 or
    higher.
* -f[no-]upc-debug 
    Enables debug calls to the UPC runtime. Off by default.
* -x upc 
    Forces sources to be treated as UPC.

#### Options controlling UPC pointer representation
These options
determine the size and format of a UPC pointer to shared. Different
values of this option are not binary compatible. `libupc` must also be
configured to support the chosen representation using the configuration
variable `LIBUPC_CONFIGURATIONS`. In addition, these options must be
passed to the linker as well as the compiler, so that the linker can
choose the correct library.

### Note

If you recieve an error message like `Can't find '-lupc-s'`, it means
that libupc was not configured to support this configuration. To solve
this, just add the library suffix (in this case *s*) to the list of
configurations and rebuild.

* -fupc-pts=[packed|struct] 
    Controls the UPC pointer-to-shared representation. The packed
    representation fits a UPC pointer into a single C pointer. The
    struct representation allows larger implementation limits at the
    cost of using more memory. Defaults to `packed`.
* -fupc-pts-vaddr-order=[first|last] 
    Controls the order of UPC pointer-to-shared members. Applies to both
    the struct and packed representations.
* -fupc-packed-bits=*phase*,*thread*,*addr* 
    Specifies the number of bits in each field of a UPC
    pointer-to-shared. Defaults to `20,10,34`. Requires
    `-fupc-pts=packed`.

#### Building on Mac OS X
To correctly build on Mac OS X the following Cmake options must be
provided:

`
-DCMAKE_C_COMPILER=/usr/bin/cc
-DCMAKE_CXX_COMPILER=/usr/bin/c++
-DLIBUPC_ENABLE_LINK_SCRIPT=FALSE
`

