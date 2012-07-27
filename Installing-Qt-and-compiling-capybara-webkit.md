capybara-webkit depends on a WebKit implementation from Qt (version >= 4.6), a cross-platform
development toolkit. You'll need to download the Qt libraries to build and install the gem.

If you get an error when building, along the lines of `fatal error: QObject: No such file or directory`, you might be attempting the build against Qt3. Either uninstall Qt3, or make sure that the `qmake` in your `PATH` links to Qt4.

### OS X Mountain Lion 10.8
#### Homebrew
Install Qt via [homebrew](http://mxcl.github.com/homebrew/).
Regular procedure is, first update the formulas, then try installing the built binary with:

    brew update
    brew install qt

If that doesn't work, try building it from source (which can take more than an hour):

    brew install qt --build-from-source

For now, just after the release of Mountain Lion, QtWebKit doesn't build. So there is a workaround patch submitted to homebrew and probably will be incorporated. Meanwhile, you can use [this formula](https://raw.github.com/mattyr/homebrew/0db4389e03a0154d4f91c169012683300cf85794/Library/Formula/qt.rb) by,

    brew edit qt
    # replace everything with the contents at the link above, save and quit
    brew install qt --build-from-source

will do a trick.

### OS X Lion 10.7
#### Homebrew
Install Qt via [homebrew](http://mxcl.github.com/homebrew/). First update the formulas, then try installing the built binary with:

    brew update
    brew install qt

If that doesn't work, try building it from source (which can take more than an hour):

    brew install qt --build-from-source

#### Macports
Install Qt via [macports](http://www.macports.org/).

    sudo port install qt4-mac-devel

It took over three hours on i5 2.3 GHz with 8GB RAM, because it's compiling the Qt libraries.

### OS X < 10.7

The 4.8.0 release was bundled for OS X Lion only (see: https://bugreports.qt.nokia.com/browse/QTBUG-23157). Using the 4.8.0 release will result in errors like:

    dyld: Symbol not found: _kCFWebServicesProviderDefaultDisplayNameKey
    Referenced from: /Library/Frameworks/QtWebKit.framework/Versions/4/QtWebKit
    Expected in: /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

Try the [4.7.0](http://get.qt.nokia.com/qt/source/qt-mac-opensource-4.7.0.dmg) release until this is remedied. 

**An updated homebrew formula for qt will now install a snow-leopard compatible 4.8.1 release.  'brew install qt' now works on OS X 10.6**

### Ubuntu

    sudo apt-get install libqt4-dev libqtwebkit-dev

### Ubuntu 10.04 LTS

    sudo apt-get install libqt4-dev

### Debian Stable

    sudo apt-get install libqt4-dev

### Fedora

    yum install qt-webkit-devel

### Fedora 16

    yum install qtwebkit-devel

If you are using a recent version of Fedora, the ```qmake``` executable is now called ```qmake-qt4```. This will cause the gem installation to fail. So you need to add an environment variable your profile or the system profile.

    export QMAKE=/usr/bin/qmake-qt4

### Gentoo Linux

    emerge x11-libs/qt-webkit

### Arch Linux

    pacman -S qt qtwebkit

### openSUSE 11.4

    sudo zypper in libqt4-devel libQtWebKit-devel

### CentOS 6.2

    rpm -i http://dl.atrpms.net/el6-x86_64/atrpms/stable/atrpms-repo-6-5.el6.x86_64.rpm
    yum install --enablerepo=atrpms-testing qt47-webkit-devel
    export QMAKE=/usr/bin/qmake-qt47

### Other Linux distributions

[Download this package](http://qt.nokia.com/downloads/linux-x11-cpp).

### Windows

You need to install QT 4.7.x OpenSource edition (with support for mingw32) AND add Qt's bin directory to path.

[Download](http://qt.nokia.com/downloads/windows-cpp)