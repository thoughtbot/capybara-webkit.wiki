capybara-webkit depends on a WebKit implementation from Qt, a cross-platform
development toolkit. You'll need to download the Qt libraries to build and
install the gem.

### OS X Lion 10.7

Install Qt via [homebrew](http://mxcl.github.com/homebrew/). First try installing the built binary with:

    brew install qt

If that doesn't work, try building it from source (which can take more than an hour):

    brew install qt --build-from-source

### OS X < 10.7

Download the [non-debug Cocoa package](http://qt.nokia.com/downloads/qt-for-open-source-cpp-development-on-mac-os-x) (the smaller of the two downloads).

### Ubuntu

    apt-get install libqt4-dev

### Fedora

    yum install qt-webkit-devel

### Gentoo Linux

    emerge x11-libs/qt-webkit

### Other Linux distributions

[Download this package](http://qt.nokia.com/downloads/linux-x11-cpp).
