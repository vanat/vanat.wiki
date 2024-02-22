# Installation

## System Requirements

The Vana has a few system requirements.You will need to make sure your desktop meets the following requirements:

* vala (>=0.36)
* meson (>=0.40)
* git
* gio-2.0
* gee-0.8
* gobject-2.0
* libarchive
* libsoup-2.4
* json-glib-1.0

## Installing Vanat on Linux

Make the clone of the repository and then go to the folder.

```
git clone https://github.com/vanat/vanat.git
```

Access the project folder

```
cd vanat
```

Run meson build to configure the build environment. Change to the build directory and run ninja test to build and run automated tests

```
meson build && cd build
```

```
meson configure -Dprefix=/usr 
```

```
ninja 
```

To install, use ninja install, then execute with valet

```
sudo ninja install
```

To verify that Vanat has been properly installed, type in the terminal:

```
vanat -v
```

If the output is correctly installed, the output should be:

> vanat version 0.1.0

## Installing Vanat on MacOS

```
brew install libsoup-2.4
```

```
brew install libarchive
```

```
brew install icu4c
```

```
export LDFLAGS="-L/usr/local/opt/libarchive/lib -L/usr/local/opt/libsoup@2/lib -L/usr/local/opt/icu4c/lib"
export CPPFLAGS="-I/usr/local/opt/libarchive/include -I/usr/local/opt/libsoup@2/include -I/usr/local/opt/icu4c/include"
```

```
export PKG_CONFIG_PATH="/usr/local/opt/libarchive/lib/pkgconfig:/usr/local/opt/libsoup@2/lib/pkgconfig:/usr/local/opt/libarchive/lib/pkgconfig:/usr/local/opt/icu4c/lib/pkgconfig:$PKG_CONFIG_PATH"
```



