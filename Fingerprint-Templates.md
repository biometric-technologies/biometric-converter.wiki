# About

Fingerprint template is an intermediate data format, essentially a file, used in human fingerprint recognition
algorithms that carries interesting fingerprint features found on the fingerprint. Most fingerprint recognition
algorithms have their native template format that fits the algorithm. Sharing templates between algorithms is a bad
idea, but organizations like ANSI and ISO have nevertheless developed shared template formats, which now have numerous
implementations.

# Overview of supported formats

### ANSI/INCITS 378

This Standard specifies a concept and data format for representation of fingerprints using the fundamental notion of
minutiae. The data format is generic, so it can be used in a wide range of application areas where automated fingerprint
recognition is involved. No application-specific requirements or features are addressed in this standard. The Standard
contains definitions of relevant terms, a description of where minutiae shall be defined, a data format for containing
the data, and conformance information.

* **ANSI INCITS 378-2004**, abbreviated ANSI 378-2004 or just ANSI 378, is a minutiae-based fingerprint template format
  published by ANSI in 2004.
* **ANSI INCITS 378-2009[R2014]**, abbreviated ANSI 378-2009 or just ANSI 378, is a minutiae-based fingerprint template
  format
  published by ANSI in 2009. It is an incompatible redesign of ANSI 378-2004 offering some small improvements in the
  format.
* **ANSI INCITS 378:2009/AM 1:2010[R2015]**, abbreviated ANSI 378-2009/AM1 or just ANSI 378-2009 or ANSI 378, is a small
  backwards-compatible update to ANSI 378-2009 published by ANSI in 2010. It is the third version of ANSI's
  minutiae-based
  fingerprint template format.

### ISO 19794-2

This Standard specifies a concept and data formats for representation of fingerprints using the fundamental notion of
minutiae. It is
generic, in that it may be applied and used in a wide range of application areas where automated fingerprint recognition
is involved.

* **ISO/IEC 19794-2:2005/Cor.1:2009**, abbreviated ISO 19794-2:2005 or just ISO 19794-2, is a minutiae-based fingerprint
  template format published by ISO in 2005 and largely based on ANSI 378-2004. It is incompatible with ANSI 378-2004
  even though it shares many traits with it, including magic header and version number. Smartcard variation is described
  separately.
* **ISO/IEC 19794-2:2011/Cor.1:2012**, abbreviated ISO 19794-2:2011 or just ISO 19794-2, is a minutia-based fingerprint
  template format published by ISO in 2011. It is a major redesign of ISO 19794-2:2005 that shares very little with its
  predecessor. It is incompatible with ANSI 378-2009 even though it shares a magic header and version number with it.
