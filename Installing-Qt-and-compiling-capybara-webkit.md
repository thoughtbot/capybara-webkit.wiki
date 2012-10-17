capybara-webkit depends on a WebKit implementation from Qt (version >= 4.6), a cross-platform
development toolkit. You'll need to download the Qt libraries to build and install the gem.

If you get an error when building, along the lines of `fatal error: QObject: No such file or directory`, you might be attempting the build against Qt3. Either uninstall Qt3, or make sure that the `qmake` in your `PATH` links to Qt4.

### OS X Mountain Lion 10.8
#### Homebrew
Install Qt via [homebrew](http://mxcl.github.com/homebrew/). Grab latest Qt Formula (newer than this commit: https://github.com/mxcl/homebrew/commit/2547ffd)
Regular procedure is, first update the formulas, then try installing the built binary with:

    brew update
    brew install qt

If that doesn't work, try building it from source (which can take more than an hour):

    brew install qt --build-from-source

Mountain Lion doesn't include X11, you need to install it from http://xquartz.macosforge.org/landing/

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

### CentOS 6.3

    You cannot use qt47, it will conflict with the qt version that comes with 6.3. To be able to compile I had to add /usr/lib64/qt4/bin/ to my $PATH variable.

### CentOS 5.8 (and possibly below)

    vim /etc/yum.repos.d/atrpms-testing.repo

Copy & paste the following into vim:

    [atrpms-testing]
    name=EL $releasever - $basearch - ATrpms
    baseurl=http://dl.atrpms.net/el$releasever-$basearch/atrpms/testing
    gpgkey=http://ATrpms.net/RPM-GPG-KEY.atrpms
    gpgcheck=1
    enabled=0

Save & close the file (`:wq`) and run the following:

    rpm --import http://packages.atrpms.net/RPM-GPG-KEY.atrpms
    yum --enablerepo=atrpms-testing install qt47-webkit-devel qt47-devel sqlite
    vim /etc/profile.d/qt.sh
    export PATH=$PATH:/usr/lib/qt47/bin
    export QMAKE=/usr/lib/qt47/bin/qmake-qt47

And finally, to install capybara-webkit (since for some reason remote install fails):

    gem fetch capybara-webkit
    gem install capybara-webkit.*.gem
    rm capybara-webkit.*.gem

### Other Linux distributions

[Download this package](http://qt.nokia.com/downloads/linux-x11-cpp).

### FreeBSD

Install the webkit library port from /usr/ports/www/qt4-webkit.

### Windows

You need a working Ruby installation with proper mingw32 compilation toolchain. You can use RubyInstaller and its DevKit available [here](http://rubyinstaller.org/downloads).
You also need to install QT 4.7.x OpenSource edition (with support for mingw32) AND add Qt's bin directory to path.

[Download](http://qt.nokia.com/downloads/windows-cpp)