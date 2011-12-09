# zbuf

_zbuf_ is a class defined in `libpub/zstr.h` that OKWS uses a a buffer, that
implements an intelligent _gzip_ algorithm on data in the buffer.  In
particular, caches as much of the computation as possible, based on pre-gzipped
chunks of incoming data.
