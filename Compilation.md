# Compilation
CMake is the preferred method for compiling n2n.

## Linux
Generate makefiles with cmake:

    ~/n2n$ mkdir build
    ~/n2n$ cd build
    ~/n2n/build$ cmake --build ./ ../
    -- The C compiler identification is GNU
    -- The CXX compiler identification is GNU
    -- Check for working C compiler: gcc
    -- Check for working C compiler: gcc -- works
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Check for working CXX compiler: g++
    -- Check for working CXX compiler: g++ -- works
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    -- Configuring done
    -- Generating done
    -- Build files have been written to: ~/n2n/build
    ~/n2n/build$ make


## Win32
Use the CMake GUI for creating the Visual Studio Project files or use the command line:

    C:\n2n> mkdir build
    C:\n2n> cd build
    C:\n2n\build> cmake -G "Visual Studio 10" --build .\ ..\
    -- Check for working C compiler using: Visual Studio 10
    -- Check for working C compiler using: Visual Studio 10 -- works
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Check for working CXX compiler using: Visual Studio 10
    -- Check for working CXX compiler using: Visual Studio 10 -- works
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    -- Configuring done
    -- Generating done
    -- Build files have been written to: C:/n2n/build

Then use the generated n2n.sln for compilation.

## Cross compiling on Linux for Win32