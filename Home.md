# sfslite

sfslite is a stripped-down version of the [SFS](http://www.fs.net) asynchronous development libraries, maintained as part of the OKWS port.  It's very portable and doesn't assume the existing of any thread packages.  It also comes bundled witht the [Tame](wiki/tame) programming tool and libraries, which simplifies event programming.

This is the main documentation center for the sfslite librares.  Feel free to contribute to it.

## The SFS Programming Libraries

The SFS programming libraries were originally written by David Mazières for the **S**elf-Certifying **F**ile**S**ystem (see [www.fs.net](http://www.fs.net)).  [OKWS](https://github.com/okws/okws) does not require the whole SFS system (though it is compatible with it); rather, it just requires the SFS programming libraries (made available here).

sfslite has libraries for:

  * [asynchronous networking programming](/okws/sfslite/wiki/overview)
  * [asynchronous RPC programming](libarpc) (using [SUN RPC](http://www.faqs.org/rfcs/rfc1831.html))
  * [cryptography](/okws/sfslite/wiki/libcrypt)

While there is not a lot of detailed API documentation, over the years, some information has accumulated, including:

  * A brief [tutorial](http://pdos.csail.mit.edu/6.824-2002/async/) on the very basics,
  * A short [white paper](http://pdos.csail.mit.edu/6.824-2004/doc/libasync.ps) on SFS/sfslite library programming,
  * assorted [tips](/okws/sfslite/wiki/tips).
  * [Tips for maintaining the FreeBSD port](/okws/sfslite/wiki/FreeBsd-Port-Tips), though I've given up on it...

## Table of Contents
  - [Installing sfslite](/okws/sfslite/wiki/install)
  - [Overview of the Source Tree](/okws/sfslite/wiki/overview)
  - [Tame](/okws/sfslite/wiki/tame)
