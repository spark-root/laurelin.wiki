There are essentially three parts: (1) array representations, (2) interpretations, and (3) the `ArrayBuilder`.

The array representations are a Numpy and Awkward-Array replacement, implementing only the numerical, contiguously-sliced, N-dimensional arrays of Numpy and jagged arrays of Awkward-Array. To get Numpy's "view" capabilities (in which an array and a slice of that array share underlying data), we rely heavily on Java's [Buffer](https://docs.oracle.com/javase/8/docs/api/java/nio/Buffer.html) class, which has subclasses `ByteBuffer` (used for our `RawArray`) and specializations for each data type (integers and floating point numbers of various widths).

To make the translation from Numpy to Java's `Buffer`, we consider an underlying array with elements labeled from `0` to `capacity` and a view `underlying[position:limit]` where `position` is the first element we're viewing and `limit` is one after the last element we're viewing. Java's `capacity`, `position`, and `limit` are element numbers, not bytes. For example, if we view a `DoubleBuffer` as a `ByteBuffer`, all three positions get multiplied by 8.

Note that Java's [ByteBuffer.duplicate](https://docs.oracle.com/javase/8/docs/api/java/nio/ByteBuffer.html#duplicate--) creates a new object pointing at the buffer but _does not copy the buffer itself_. We therefore use `ByteBuffer.duplicate` to make slices in a way that we would use `ndarray.__getitem__` in Numpy. Since only `ByteBuffer` has this method, we store all `PrimitiveArray` data in `ByteBuffers` (see [this member](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/PrimitiveArray.java#L16)) instead of type-specialized buffers.

The slicing operation, `underlying[position:limit]`, is abstracted in [Array.clip](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/Array.java#L22), a virtual method implemented by all `Array` subclasses. The slicing arithmetic is done on bytes to make use of `ByteBuffer.duplicate`.



