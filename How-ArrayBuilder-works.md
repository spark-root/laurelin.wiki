There are essentially three parts: (1) array representations, (2) interpretations, and (3) the `ArrayBuilder`.

The array representations are a Numpy and Awkward-Array replacement, implementing only the numerical, contiguously-sliced, N-dimensional arrays of Numpy and jagged arrays of Awkward-Array. To get Numpy's "view" capabilities (in which an array and a slice of that array share underlying data), we rely heavily on Java's [Buffer](https://docs.oracle.com/javase/8/docs/api/java/nio/Buffer.html) class, which has subclasses `ByteBuffer` (used for our `RawArray`) and specializations for each data type (integers and floating point numbers of various widths).

To make the translation from Numpy to Java's `Buffer`, we consider an underlying array with elements labeled from `0` to `capacity` and a view `underlying[position]` where `position` is the first element we're viewing and `limit` is one after the last element we're viewing. Java's `capacity`, `position`, and `limit` are element numbers, not bytes. For example, if we view a `DoubleBuffer` as a `ByteBuffer`, all three positions get multiplied by 8.



