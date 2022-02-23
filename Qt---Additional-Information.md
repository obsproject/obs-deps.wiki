The following is a list of changes/patches applied to Qt as part of obs-deps.

# 0001-QTBUG-74606

This is a backport of a patch released as part of Qt 6.3.0, as described in [QTBUG-74606](https://bugreports.qt.io/browse/QTBUG-74606):

> floating QDockWidget with native child widget fails to show() after closing it

Browser docks are made up of a QDockWidget which contains a CEF browser window (which is always based on a native window). As such, when a dock was detached from the main OBS window and closed, it wasn't possible to reopen it. This patch re-enables expected behavior of floating QDockWidgets.

# 0002-QTBUG-90370

This patch fixes issues with scaling of menu bar icons starting with macOS Big Sur as reported in [QTBUG-90370](https://bugreports.qt.io/browse/QTBUG-90370):

> SystemTrayIcon icon too big /squashed on second screen

This fix is already applied in Qt 6.1.0.

# 0003-QTBUG-97855

This patch fixes an issue introduced by a missing include/Qt relying an an implicit include as reported in [QTBUG-97855](https://bugreports.qt.io/browse/QTBUG-97855):

> Fails to build Qt 6.2.1 using xcode 13.1

This was only fixed in Qt 6.2.2.

# 0004-fix-sdk-version-check

Fixes the QMake project file for macOS targets to run less verbose build output and also accept macOS SDK versions up to 12.1 (instead of 10.15) to suppress warnings during the build process.

# 0005-qmake-append-cflags-and-ldflags

Fixes the QMake makefile to extend (instead of replacing) C++ compiler flags and linker flags as specified on the command line - required for cross-compilation and Universal architecture builds on macOS