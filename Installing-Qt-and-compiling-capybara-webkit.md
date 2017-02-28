## Instructions for Editing This Page

If you don't see your system here and you get capybara-webkit to compile using Qt 5, please edit this page to share your knowledge with future users.

**Please do not edit this page to recommend Qt 4!**

Qt 4 is several years old and contains a version of WebKit with many serious defects. Support for Qt 4 will be dropped in any future feature releases and is not supported by the capybara-webkit team. If you add instructions to this page, please make sure your instructions build using Qt 5.

Thanks for contributing!

## Instructions for Installing

capybara-webkit depends on a WebKit implementation from Qt, a cross-platform
development toolkit. You'll need to download the Qt libraries to build and install the gem. You should install at least version 5.0, as the 4.8 series is now fairly old and contains a number of bugs that have since been fixed.

If you get an error when building, along the lines of `fatal error: QObject: No such file or directory`, you might be attempting the build against an older version of Qt. Make sure that the `qmake` in your `PATH` links to the latest version of Qt you have installed.

    which qmake # to see where it links
    rm `which qmake` # IF it is linking to an old version 

### Table of Contents
+ [macOS Sierra 10.12](#macos-sierra-1012)
+ [Xcode 8.0](#xcode-80)
+ [OS X El Capitan 10.11 and Yosemite 10.10](#os-x-el-capitan-1011-and-yosemite-1010)
    - [Homebrew](#homebrew)
    - [Macports](#macports)
+ [OS X Mavericks 10.9 and Mountain Lion 10.8](#os-x-mavericks-109-and-mountain-lion-108)
    - [Qt Official Distribution](#qt-official-distribution)
    - [Homebrew](#homebrew-1)
    - [Video playback (mp4) on OSX requires Qt 5](#video-playback-mp4-on-osx-requires-qt-5)
+ [OS X Lion 10.7](#os-x-lion-107)
    - [Homebrew](#homebrew-2)
    - [Macports](#macports-1)
+ [Debian testing, unstable, stable (wheezy, Jessie), gitlab-ci, Ubuntu](#debian-testing-unstable-stable-wheezy-jessie-gitlab-ci-ubuntu)
+ [Ubuntu Trusty (14.04)](#ubuntu-trusty-1404)
+ [Ubuntu Xenial (16.04)](#ubuntu-xenial-1604)
+ [Fedora 24, 25](#fedora-24-25)
+ [Gentoo Linux](#gentoo-linux)
+ [Arch Linux](#arch-linux)
+ [openSUSE 13.2, openSUSE Leap 42.1](#opensuse-132-opensuse-leap-421)
+ [CentOS 7](#centos-7)
+ [CentOS 6.7](#centos-67)
+ [CentOS 5.8 (and possibly below)](#centos-58-and-possibly-below)
+ [Alpine Linux 3.4](#alpine-linux-34)
+ [FreeBSD](#freebsd)
+ [Windows](#windows)

### macOS Sierra 10.12

Qt 5.5 compilation is broken on Sierra, but we can work around that by directly using the Qt 5.5 binaries.

1. Download and install [qt-opensource-mac-x64-clang-5.5.1.dmg](https://download.qt.io/archive/qt/5.5/5.5.1/qt-opensource-mac-x64-clang-5.5.1.dmg) from the [Qt website](https://download.qt.io/archive/qt/5.5/5.5.1). 
  - Verify download using [securely published checksum](https://download.qt.io/archive/qt/5.5/5.5.1/qt-opensource-mac-x64-clang-5.5.1.dmg.mirrorlist)
  - Install with default options
2. Follow the instructions in the [Xcode 8.0](#xcode-80) section below. You can find the `default_pre.prf` file at `~/Qt5.5.1/5.5/clang_64/mkspecs/features/mac/default_pre.prf`.
3. Install `capybara-webkit` with `PATH=~/Qt5.5.1/5.5/clang_64/bin:$PATH gem install capybara-webkit`

As an alternative to downloading the binary Qt 5.5.1, you can also install (currently) Qt 5.8.0 using homebrew using the following command: `brew install qt5 --with-qtwebkit`. The flag is needed as qtwebkit is no longer included in Qt by default. Installing this way takes a while as it compiles Qt completely from source (on a 2GHz i7 Macbook Air it took nearly 4 hours or 2hrs on a 2.7GHz i7 MacBook Pro).

Upon completion you may need to force Homebrew to symlink those binaries into your `/usr/local/bin` directory by running the following command: `brew link --force qt5`.

I had no troubles building Qt 5.8.0 through `homebrew` with the above command, but bundler still failed to  find `qmake`. I had to add the path to `qmake` to my bash path using `export PATH=$PATH:/usr/local/Cellar/qt5/5.8.0_1/bin` (as I was using `homebrew`). The path may of course vary according to the version you happen to pick up.

Homebrew only: a [comment on issue #885](https://github.com/thoughtbot/capybara-webkit/issues/885#issuecomment-199502619) has simpler instructions; the following are the commands to execute

    brew tap homebrew/versions
    brew install qt55
    brew link --force qt55

With the addition of changing your PATH from `/usr/local/opt/qt5/bin/qmake` to `/usr/local/opt/qt55/bin/qmake`.

### Xcode 8.0

With Xcode 8.0, when trying to compile the gem you may get the error `Project ERROR: Xcode not set up properly. You may need to confirm the license agreement by running /usr/bin/xcodebuild.` — even *after* confirming the license agreement. This is an [upstream Qt bug](https://bugreports.qt.io/browse/QTBUG-55649) that can be worked around by following these instructions:

1. Find the Qt install folder, which will depend on your package manager's settings: `/usr/local/Cellar/qt55` for Homebrew, `/opt/local/libexec/qt5(-mac)` for macports
2. Open `[Qt_install_folder]/[Qt_version](/clang_64 || )/mkspecs/features/mac/default_pre.prf` in a text editor
3. If you can't find the file, look for it by searching all files for the following line by running `grep -rn /usr/bin/xcrun .` in the `[Qt_install_folder]` or `[Qt_version]` directory
4. Find the line with this text (for me it was line 15):

        isEmpty($$list($$system("/usr/bin/xcrun -find xcrun 2>/dev/null"))): \

    Replace line with:

        isEmpty($$list($$system("/usr/bin/xcrun -find xcodebuild 2>/dev/null"))): \

5. Save & re-install the gem

### OS X El Capitan 10.11 and Yosemite 10.10

Install with either homebrew or macports

#### Homebrew

Qt 5.5 is the last version of Qt that capybara-webkit will support. The Qt project has dropped the WebKit bindings from binary releases in 5.6. 

Install Qt 5.5 with homebrew:

    brew tap homebrew/versions
    brew install qt55

The Homebrew formula for qt55 is keg only which means binaries like `qmake` will not be symlinked into your 
`/usr/local/bin` directory and therefore will not be available for `capybara-webkit`.

To force Homebrew to symlink those binaries into your `/usr/local/bin` directory you can run: 

    brew link --force qt55

After running this command you should get the following output:

    $ which qmake
    /usr/local/bin/qmake

#### Macports

Install qt5 with macports:
```bash
sudo port install qt5 qt5-qtwebkit # It's not qt5-mac anymore.
```

The default location for qt5's qmake is ```/opt/local/libexec/qt5/bin/qmake```.
If the qmake on path is different, you can indicate the correct one with QMAKE environment variable.

    QMAKE=/opt/local/libexec/qt5/bin/qmake gem install capybara-webkit

### OS X Mavericks 10.9 and Mountain Lion 10.8

#### Qt Official Distribution
Go to the QT website ([general downloads site](http://qt-project.org/downloads)) and download the latest stable version of Qt.

Open the `dmg` files and install.

Note: if using the official packages and the Xcode compiler, ensure that the command line tools are installed as well. Otherwise compiling will result in precompiled header errors, and the QT_VERSION_CHECK macro will not be found.

#### Homebrew
Install Qt via [homebrew](http://brew.sh/). Grab latest Qt Formula (newer than this commit: https://github.com/mxcl/homebrew/commit/2547ffd)
Regular procedure is, first update the formulas, then try installing the built binary with:

    brew update
    brew install qt

If linking fails, ensure `/usr/local/Frameworks` exists and that you can write to it, and run `brew link qt`. If installation fails for some other reason, try building it from source (which can take more than an hour):

    brew install qt --build-from-source

Mountain Lion and newer versions of OS X don't include X11, so it needs to be installed from http://xquartz.macosforge.org/landing/

#### Video playback (mp4) on OSX requires Qt 5

capybara-webkit does work with mp4 videos on OSX 10.9 Mavericks, but not with Qt 4.8.6, only with Qt 5 (due to the updated Webkit implementation that ships with Qt 5). See [this blog post](http://magnemg.tumblr.com/post/113251336220/how-to-solve-a-capybara-webkit-and-video-js), if interested in the details. Please note that some users have experienced hangs with Qt 5, while others have not. It might depend on your use case. 

Qt 5 sadly [requires the full Xcode to be installed](https://wiki.qt.io/Qt_5.4.0_Known_Issues#QtWebEngine) (> 5 GB), as opposed to previous versions of Qt which didn't. NB: We warn against using tools that try to avoid installing the full Xcode by overwriting system files in /usr/bin, since that has caused problems for other users, forcing them to reinstall OSX.

When installing Qt 5, Qt 4.x should be uninstalled, to prevent interference.
You can download the official Qt 5 dmg and install it that way, as previously explained. Once installed via the package, one simply needs to set the QMAKE environment variable and bundle.
Or you can upgrade with Homebrew, in the following way:

    brew uninstall qt
    brew install qt5
    ln -s /usr/local/Cellar/qt5/5.4.1/bin/qmake /usr/local/bin/qmake

The last line is to symlink qmake, so that `qmake -v` will run and report: `QMake version 3.0
Using Qt version 5.4.1 in /usr/local/Cellar/qt5/5.4.1/lib`. Your Qt 5 version might be more recent than 5.4.1. Also run `brew doctor` afterwards, to make sure everything is fine.

### OS X Lion 10.7
#### Homebrew
Install Qt via [homebrew](http://brew.sh/). First update the formulas, then try installing the built binary with:

    brew update
    brew install qt

If that doesn't work, try building it from source (which can take more than an hour):

    brew install qt --build-from-source

#### Macports
Install Qt via [macports](http://www.macports.org/).

    sudo port install qt5-mac

### Debian testing, unstable, stable (wheezy, Jessie), gitlab-ci, Ubuntu

    sudo apt-get install qt5-default libqt5webkit5-dev gstreamer1.0-plugins-base gstreamer1.0-tools gstreamer1.0-x

[QtWebKit now requires gstreamer](https://github.com/thoughtbot/capybara-webkit/issues/782#issuecomment-157073749); without gstreamer you may get [`EOFError`s on `visit`](https://github.com/thoughtbot/capybara-webkit/issues/782).

### Ubuntu Trusty (14.04)

    sudo apt-get install libqt4-dev libqtwebkit-dev

### Ubuntu Xenial (16.04)

    sudo apt-get install qt5-default libqt5webkit5-dev

### Fedora 24, 25

To install using qt5:

     [sudo] dnf install qt5-qtwebkit-devel
     export QMAKE=/usr/bin/qmake-qt5

### Gentoo Linux

    emerge dev-qt/qtwebkit

Having both qt4 and qt5 on your system at once might cause trouble when compiling capybara-webkit, due to the qmake linking to qt4, when the package `dev-qt/qtwebkit` was installed for qt5. To resolve this issue, specify the qt/qmake version manually: 

    export QT_SELECT=qt5
    bundle install OR gem install capybara-webkit

### Arch Linux

    pacman -S qt5-base qt5-webkit

### openSUSE 13.2, openSUSE Leap 42.1

    zypper install libqt4-devel libQtWebKit-devel

### CentOS 7

You can compile the source code, but adding the epel repository is way faster and easier:

```
sudo yum install epel-release
sudo yum install qt5-qtwebkit-devel
QMAKE=/usr/lib64/qt5/bin/qmake gem install capybara-webkit
echo "PATH=/usr/lib64/qt5/bin:$PATH" >> ~/.bash_profile
```

### CentOS 6.7

Instead of compiling source code, add the EPEL repository and qt5-webkit-devel by performing:

```
sudo yum install epel-release
sudo yum install qt5-qtwebkit-devel
QMAKE=/usr/lib64/qt5/bin/qmake gem install capybara-webkit
```

It's that easy! (If you want qmake to always work, add /usr/lib64/qt5/bin/ to your PATH variable)

### CentOS 5.8 (and possibly below)

If you know how to compile using Qt 5 under CentOS 5.8, please edit this page and add instructions.

### Alpine Linux 3.4

```
apk add qt5-qtwebkit-dev
QMAKE=/usr/lib/qt5/bin/qmake gem install capybara-webkit
```

### FreeBSD

If you know how to compile using Qt 5 under FreeBSD, please edit this page and add instructions.

### Windows

The main thing in the installation below is to have the binaries for ruby, DevKit and QT, compiled for the same MinGW version, which in this case is **MinGW 4.7 32 bits**.

Install the **32 bits** version of ruby 2.3:  
https://dl.bintray.com/oneclick/rubyinstaller/rubyinstaller-2.3.3.exe

Install the **32 bits** version of DevKit for MinGW 4.7:  
https://dl.bintray.com/oneclick/rubyinstaller/DevKit-mingw64-32-4.7.2-20130224-1151-sfx.exe

Link DevKit and ruby following the quick start instructions:  
https://github.com/oneclick/rubyinstaller/wiki/Development-Kit#quick-start

Download the **32 bits** QT installer for windows:  
http://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe

Use the installer in the step above and install the QT 5.0.2 / MinGW 4.7 version.  
Add this to your PATH environment variable:  
```
c:\Qt\5.0.2\mingw47_32\bin\  
```
Execute this:
```ruby
gem install capybara-webkit  
```
You’ll get an error like this one: No such file or directory @ rb_sysopen - src/debug/webkit_server.exe (Errno::ENOENT)  
Go to:  
```
c:\ruby23\lib\ruby\gems\2.3.0\gems\capybara-webkit-*.*.*\src\release\  
```
copy webkit-server.exe to a temporary location  
Execute again:  
```ruby
gem install capybara-webkit
```
Before it finishes compiling copy webkit-server.exe to:  
```
c:\ruby23\lib\ruby\gems\2.3.0\gems\capybara-webkit-*.*.*\src\debug\  
```
After the step above, the gem should be successfully compiled.  