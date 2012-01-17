# Installing sfslite

I used to maintain FreeBSD ports for sfslite but have had trouble submitting patches that pass all 64-bit tests, etc.  If you want to help me update the port, please let me know.  Instructions are still included for the FreeBSD port.

## Dependencies

sfslite depends on [GMP](http://www.swox.com/gmp/)


## Getting Source and Building


### From SVN

The currently supported branch is sfslite 1.2, available from GitHub:

  % git clone https://github.com/okws/sfslite 


### Build Options

In all of the above cases, use the `--enable-tutorial` flag to `configure` to enable compilation of tutorial files, especially those pertaining to the new [tame](tame) system.

