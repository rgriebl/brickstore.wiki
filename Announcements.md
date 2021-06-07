## Crashes on DELL computers - 2021-05-14 [](os.type:windows)
If you are using Dell's Backup and Recovery `DBAR` Explorer extension, BrickStore will crash when opening a file open/save dialog. This problem is fixed by upgrading Dell's tool to at least version 1.9.2.8

See also https://www.dell.com/community/Productivity-Software/Backup-and-Recovery-causing-applications-using-Qt5-DLLs-to-crash/m-p/4590339#M35007

## Crashes on Windows with Intel Graphics - 2021-05-14 [](os.type:windows,os.gpu.arch:intel)
If you are using the integrated Intel Graphics instead of a dedicated graphics card, make sure you are using the latest driver. BrickStore is using OpenGL for accelerated rendering and older Intel drivers are known to cause problems in this area.

Intel provides drivers here: https://downloadcenter.intel.com/product/80939

## Crashes on Windows using the 32bit / x86 BrickStore version - 2021-06-07 [](os.type:windows,os.arch:x86_64,build.arch:i386)
You are running a 32bit version of BrickStore, although your version of Windows is capable of running the 64bit version. Please consider installing the `x64` version to avoid crashes due to BrickStore running out of memory.
You can simply run the `x64` installer to overwrite your already installed `x86` version.

You can download the installer here: https://github.com/rgriebl/brickstore/releases
