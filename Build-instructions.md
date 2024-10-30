## Build instructions (FastDOOM)

Requirements: Linux or WSL2 on Windows.

1. Install OpenWatcom v2, NASM, GNU Make and DOSBox-X
2. Execute `source fdenv.sh`
3. Build:
    - Single executable: `build.sh <executable> <parameters>` Where: "executable" is the executable name (fdoom.exe, fdoomega.exe, ...) and "parameters" can be one of these:
        * "-clean": cleans all generated OBJs, 
        * "-stub": adds the DOS/32 stub, 
        * "-debug": generates debugging exectable, needs dbgcfg.h file to be adjusted to your needs
    - All the executables + automatic DOS/32 stubs: `buildall.sh`
    - Generate a full release package (ZIP): `package.sh`

Example to build a fresh FastDoom executable ready to use on real hardware:

```
./source fdenv.sh
./build.sh fdoom.exe -clean -stub
```

## Build instructions (FDSETUP)

Requirements: Windows 3.1 or Windows 9x

1. Install Borland C++ 4.52
2. Install Laughing Dog Screen Maker 1.14
3. Run .\FDSETUP\SCREENS\MAKE.BAT (MS-DOS)
4. Open setup.ide project in Borland C++ IDE
5. Build the project