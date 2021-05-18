## Crashes on DELL computers - 2021-05-14 [](os.type:windows)
If you are using Dell's Backup and Recovery `DBAR` Explorer extension, BrickStore will crash when opening a file open/save dialog. This problem is fixed by upgrading Dell's tool to at least version 1.9.2.8

See also https://www.dell.com/community/Productivity-Software/Backup-and-Recovery-causing-applications-using-Qt5-DLLs-to-crash/m-p/4590339#M35007

## Crashes on Windows with Intel Graphics - 2021-05-14 [](os.type:windows,os.gpu.arch:intel)
If you are using the integrated Intel Graphics instead of a dedicated graphics card, make sure you are using the latest driver. BrickStore is using OpenGL for accelerated rendering and older Intel drivers are known to cause problems in this area.

Intel provides drivers here: https://downloadcenter.intel.com/product/80939

## TESTING - 2021-05-18 []()
Testing!
