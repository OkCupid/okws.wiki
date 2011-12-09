# zbuf

_zbuf_ is a class defined in //libpub/zstr.h_ that OKWS uses a a buffer, that implements an intelligent _gzip// algorithm on data in the buffer.  In particular, caches as much of the computation as possible, based on pre-gzipped chunks of incoming data.