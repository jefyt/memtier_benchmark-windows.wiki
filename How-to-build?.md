## Compiler Package

[Mingw-w64](http://mingw-w64.org/)

* GitHub [releases](https://github.com/jefyt/memtier_benchmark-windows/releases) use [tdm-gcc](https://jmeubank.github.io/tdm-gcc/).

## IDE

[Code::Blocks](http://www.codeblocks.org/)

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

## Steps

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