## Compiler Package

[Mingw-w64](http://mingw-w64.org/)

* See [tdm-gcc](https://jmeubank.github.io/tdm-gcc/) for Windows binaries

## Build Requirements

* [Code::Blocks](http://www.codeblocks.org/) (Windows IDE build)
* [Debian](https://www.debian.org/)/[Ubuntu](https://ubuntu.com/) (Command line/CI cross-build)

## Build Dependencies (Static Libraries)

* [libevent](https://libevent.org/)
* [OpenSSL](https://www.openssl.org/)

## Pre-built Libraries

<table>
  <tr>
    <th>OSS</th>
    <th>Link</th>
  </tr>
  <tr>
    <td>libevent</td>
    <td><a href='https://bintray.com/jefty/generic/libevent-windows/_latestVersion'><img src='https://api.bintray.com/packages/jefty/generic/libevent-windows/images/download.svg'></a></td>
  </tr>
  <tr>
    <td>OpenSSL</td>
    <td><a href='https://bintray.com/vszakats/generic/openssl/_latestVersion'><img src='https://api.bintray.com/packages/vszakats/generic/openssl/images/download.svg'></a></td>
  </tr>
</table>

## [Code::Blocks](http://www.codeblocks.org/) IDE Build Steps

* Build [libevent](https://libevent.org/)'s static library or download pre-built
* Build [OpenSSL](https://www.openssl.org/)'s static library or download pre-built
* Set [Code::Blocks](http://www.codeblocks.org/) default compiler's custom variables to the location of deps (dir with **include** and **lib** subdirs).
<table>
  <tr>
    <th>Variable</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>LIBEVENT32_DIR</td>
    <td>libevent 32-bit library directory</td>
  </tr>
  <tr>
    <td>OPENSSL32_DIR</td>
    <td><span style="font-weight:400;font-style:normal">OpenSSL 32-bit library directory</span><br></td>
  </tr>
  <tr>
    <td>LIBEVENT64_DIR</td>
    <td><span style="font-weight:400;font-style:normal">libevent 64-bit library directory</span><br></td>
  </tr>
  <tr>
    <td>OPENSSL64_DIR</td>
    <td>OpenSSL 64-bit library directory</td>
  </tr>
</table>

* Open **mingw/memtier_benchmark.cbp** project from **Code::Blocks IDE**
* Build and/or debug using the IDE. **Build targets**: _**Debug32**_, _**Release32**_, _**Debug64**_, _**Release64**_

## Command-line Cross-build Steps
* _**sudo dpkg --add-architecture i386**_
* _**sudo apt-get -qq update**_
* _**sudo apt-get -qq install curl git gpg autoconf libtool make automake xz-utils gcc-mingw-w64 g++-mingw-w64**_
* _**cd ./mingw**_
* _**./build.sh**_

**NOTE**: Pre-built dependencies are automatically downloaded.

## CI Cross-build Steps
* _**sh -c ./mingw/ci-debian.sh**_

**NOTE**: Pre-built dependencies are automatically downloaded.