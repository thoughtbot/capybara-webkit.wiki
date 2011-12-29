capybara-webkit depends on a WebKit implementation from Qt (version >= 4.6), a cross-platform
development toolkit. You'll need to download the Qt libraries to build and install the gem.

If you get an error when building, along the lines of `fatal error: QObject: No such file or directory`, you might be attempting the build against Qt3. Either uninstall Qt3, or make sure that the `qmake` in your `PATH` links to Qt4.

### OS X Lion 10.7

Install Qt via [homebrew](http://mxcl.github.com/homebrew/). First try installing the built binary with:

    brew install qt

If that doesn't work, try building it from source (which can take more than an hour):

    brew install qt --build-from-source

### OS X < 10.7

Download the [non-debug Cocoa package](http://qt.nokia.com/downloads/qt-for-open-source-cpp-development-on-mac-os-x) (the smaller of the two downloads).

NOTE: The 4.8.0 release was bundled for OS X Lion only (see: https://bugreports.qt.nokia.com/browse/QTBUG-23157)

Using this 4.8.0 release will result in errors like:

    dyld: Symbol not found: _kCFWebServicesProviderDefaultDisplayNameKey
    Referenced from: /Library/Frameworks/QtWebKit.framework/Versions/4/QtWebKit
    Expected in: /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

So try an older release (e.g., [4.7.0](http://get.qt.nokia.com/qt/source/qt-mac-opensource-4.7.0.dmg)) if you're running on Snow Leopard.

http://get.qt.nokia.com/qt/source/qt-mac-opensource-4.7.0.dmg

### Ubuntu

    apt-get install libqt4-dev libqtwebkit-dev

### Ubuntu 10.04 LTS

    apt-get install libqt4-dev

### Debian Stable

    apt-get install libqt4-dev

### Fedora

    yum install qt-webkit-devel

### Gentoo Linux

    emerge x11-libs/qt-webkit

### Arch Linux

    pacman -S qt qtwebkit

### Other Linux distributions

[Download this package](http://qt.nokia.com/downloads/linux-x11-cpp).