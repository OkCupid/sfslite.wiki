# tame v2

_tame_ is a generic tool for simplifying asynchronous programming
with the sfslite library.  It is the foundation for 
the [OK Web Server](https://github.com/okws/okws)
but also useful for any other sfslite based
application.  It is available under the sfslite distribution.
_tame_ is a simple C++-level rewriter.  Input files look a lot like
regular C++ files, with some small modifications.  Output files are
standard C++ files that are then compiled and linked against the
libasync libraries to produce your library or application.


## Publications

The following paper has been accepted to Usenix Annual Technical Conference,
2007.  The Wiki pages for Tame v2 should now approximately match the paper.  If
not, please report any bugs. 


    * _Events Can Make Sense_.  Max Krohn, Eddie Kohler and M. Frans Kaashoek, in USENIX 2007. [ [ps](http://pdos.lcs.mit.edu/~max/docs/tame.ps) | [ps.gz](http://pdos.lcs.mit.edu/~max/docs/tame.ps.gz) | [pdf](http://pdos.lcs.mit.edu/~max/docs/tame.pdf) ]


## Online Documentation

  - [Tutorial/Quick-Start](wiki/tame-tutorial)
  - [Data Types](wiki/tame-data)
  - [API](wiki/tame-api)
  - [Connectors](wiki/tame-connectors)
  - [Resource Management](wiki/tame-resource)
  - [Lecture Materials](wiki/tame-lecture)

## Related Work

Eddie Kohler has written a version of the _tame_ abstractions, called
[tamer](http://www.read.cs.ucla.edu/tamer).


# Contributors
  * Max Krohn
  * Eddie Kohler
  * Frans Kaashoek
  * David Mazieres
