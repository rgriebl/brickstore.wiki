**Please note**: the installers are _not_ digitally signed, so both Windows and macOS will complain
and you will have to jump through some hoops on installation (getting the necessary signing
certificates would cost around 200 EUR/year).
These unblocking procedures are necessary on each update you install!

## Windows
Only Windows 10 and 11, and only 64 bit installations are supported. As Windows doesn't have a
concept of "universal apps", there are two installers: one for Intel (x64) and one for ARM (arm64).

Start the installer, then when Windows tells you that it "protected your PC", click `More info` to
reveal the `Run anyway` button. Click that button and from there on out, it's a standard
installation process.

If you get an error message saying `Error 5: Access is denied`, then please start the installer as
Administrator (in Explorer, right-click the file and select `Run as administrator`). This shouldn't
happen, but then again we are talking about Windows...

## macOS
The application is a universal one, so you will automatically use the native ARM version when
running on an M1 powered machine and the Intel version otherwise.

Open the DMG image, drag the BrickStore icon to the `Applications` folder and eject the BrickStore
image again, as you would on any other software installation.
Then start BrickStore from your computer's `Applications` folder and macOS will tell you it "can't
be opened", but gives you no way to remove this block directly. You have to go to your
`System Preferences` (Apple menu), then to `Security & Privacy`, `General` and there you will find
an `Open Anyway` button to finally unblock BrickStore.

## Linux
Just install the package using your system's package manager, or the command line
(`sudo apt install ./package.deb`).
The only package that is being built automatically right now is for Ubuntu 22.04, but adding more
configurations to the build is possible, if there is enough demand. You can however easily build the
software yourself using the classic Unix command: `./configure && make && sudo make install`.

In addition, an AppImage installation is provided, that is completely distribution independent.
You can read more about AppImages here: https://appimage.org/

## Android
Currently in testing: https://play.google.com/store/apps/details?id=de.brickforge.brickstore

ARMv7 and ARM64 packages are also available for side-loading.

## iOS
Currently in public Testflight testing: https://testflight.apple.com/join/qIu2smfl

The IPA package cannot be installed directly, unless you have a jail-broken device.