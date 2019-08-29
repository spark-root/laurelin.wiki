There are essentially three parts: (1) array representations, (2) interpretations, and (3) the `ArrayBuilder`.

## 1. Array representations

The array representations are a Numpy and Awkward-Array replacement, implementing only the numerical, contiguously-sliced, N-dimensional arrays of Numpy and jagged arrays of Awkward-Array. To get Numpy's "view" capabilities (in which an array and a slice of that array share underlying data), we rely heavily on Java's [Buffer](https://docs.oracle.com/javase/8/docs/api/java/nio/Buffer.html) class, which has subclasses `ByteBuffer` (used for our `RawArray`) and specializations for each data type (integers and floating point numbers of various widths).

To make the translation from Numpy to Java's `Buffer`, we consider an underlying array with elements labeled from `0` to `capacity` and a view `underlying[position:limit]` where `position` is the first element we're viewing and `limit` is one after the last element we're viewing. Java's `capacity`, `position`, and `limit` are element numbers, not bytes. For example, if we view a `DoubleBuffer` as a `ByteBuffer`, all three positions get multiplied by 8.

Note that Java's [ByteBuffer.duplicate](https://docs.oracle.com/javase/8/docs/api/java/nio/ByteBuffer.html#duplicate--) creates a new object pointing at the buffer but _does not copy the buffer itself_. We therefore use `ByteBuffer.duplicate` to make slices in a way that we would use `ndarray.__getitem__` in Numpy. Since only `ByteBuffer` has this method, we store all `PrimitiveArray` data in `ByteBuffers` (see [this member](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/PrimitiveArray.java#L16)) instead of type-specialized buffers.

The slicing operation, `underlying[position:limit]`, is abstracted in [Array.clip](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/Array.java#L22), a virtual method implemented by all `Array` subclasses. The slicing arithmetic is done on bytes to make use of `ByteBuffer.duplicate`.

To handle N-dimensional primitive arrays, we make a distinction between

   * **items:** individual numbers, whether 1 or N-dimensional, same usage as Numpy;
   * **multiplicity:** the number of items in one entry, 1 for 1-dimensional;
   * **entry:** one "event," same usage as ROOT.

Thus, `itemstart` and `itemstop` are measured in units of the specialized Buffer's elements, or the number of bytes divided by `itemsize`, whereas `entrystart` and `entrystop` are measured in the same units as ROOT's `GetEntry`.

From the metadata directly in the `PrimitiveArray` class, we can only see the distinction between the top-level entry size and the bottom-level number of items in each entry—it would seem that the distinctions of how (for example) a 1000000×4×3 array differs from a 1000000×12 array is lost. Actually, this "shape" (in Numpy terms) is in the `Interpretation`, which for `PrimitiveArrays` is always an `AsDtype` (with a [List<Integer> dims](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/AsDtype.java#L31)). The `interpretation` is a [member of the Array](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/Array.java#L6).

For jagged arrays, we do the same thing as Awkward-Array with one simplification: the data contained by a jagged array are always contiguous, so we can fully define a jagged array with `content` and `offsets`. A jagged array represents a list of variable-length lists.

   * **content:** the concatenated nested lists with no demarcations between entries;
   * **offsets:** a 32-bit integer array of where each nested list starts and stops. This array always begins with `0` and has one more element than the number of entries. In Numpy's slice syntax, `offsets[:-1]` is an array of where each nested list starts (inclusive) and `offsets[1:]` is an array of where each nested list stops (exclusive), and there are exactly as many starts as number of entries, exactly as many stops as number of entries.

The [JaggedArray](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/JaggedArray.java) class is dead code and should be deleted. The [JaggedArrayPrep](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/JaggedArrayPrep.java) is the real thing and should be renamed "`JaggedArray`". The difference is that `JaggedArrayPrep` has a [counts](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/JaggedArrayPrep.java#L11) attribute which, in uproot, is only used to _build_ the `JaggedArray`, but in Laurelin, it is a permanent member because the "finalization" stage (described below) has to happen later than it does in uproot.

   * **counts:** a 32-bit integer array of the length of each nested list. It has the same number of elements as the number of entries. You could say that `counts` is a derivative of `offsets`: `counts = offsets[:-1] - offsets[1:]`.

The value of `counts` is that a counts array can be filled in parallel: to fill entries `100:200`, one does not need to know the values of entries `0:100`. When baskets are read in parallel, they don't have to lock each other to fill the whole-branch array. The value of `offsets` is that the data structure is random-access. The `offsets` are only computed once: the first time an array is finalized (and [JaggedArrayPrep.clip](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/JaggedArrayPrep.java#L30-L46) is called), the `offsets` are filled.

The intention is for jagged arrays to be treated as any other kind of array. It would even be possible to express nested jagged arrays, but they don't appear in ROOT data (in columnar form, so out of scope for Laurelin).

### Specific question: what is `JaggedArrayPrep.subarray` supposed to do?

I wasn't sure, so I looked at `PrimitiveArray.subarray`, which are implemented. It looks like `array.subarray()` in Laurelin means what `array[0]` would mean in Numpy/Awkward: reduce an `N`-dimensional array to an `N-1`-dimensional array by taking the first element in the first dimension.

I think this was a later addition because Spark's `ColumnVector` works in a surprising way: TTreeColumnVector [calls ArrayBuilder.getArray](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/spark_ttree/TTreeColumnVector.java#L114-L119) with knowledge of which `rowId` (i.e. entry number) that we want, so we view (i.e. `clip`) the `Array` starting at exactly the entry we want. So the view gives us `[what_we_want, other stuff...]` and we need to pick the zeroth element of that. Thus, `subarray` is a method whose purpose is to select the first element of a more-than-one dimensional array (either fixed-size 2-dimensional or jagged).

With this interpretation, it looks like [JaggedArrayPrep.subarray](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/JaggedArrayPrep.java#L52-L55) should be

```java
@Override
public Array subarray() {
    return this.content.clip(this.offsets.get(0), this.offsets.get(1));
}
```

after ensuring that `offsets` is not `null` (perhaps the [code that generates it](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/JaggedArrayPrep.java#L31-L41) should be moved out of `JaggedArrayPrep.clip` into a private method that both call.

## 2. Interpretations

Interpretations are both metadata for an `Array`, describing what would in Numpy be called its `dtype` and `shape`, and also a machine for converting bytes from ROOT TBaskets into an `Array`. The workflow for this machine is as follows:

   1. An entry range for a TBranch is specified. We'll want an `Array` representing all the data from `entrystart` to `entrystop`, with no regard for which basket the data are in.
   2. A specific `Interpretation` is given for the TBranch. This is determined by inspecting TBranch metadata, such as the `TLeaf`.
   3. TBranch metadata doesn't specify the number of items (which we need to allocate the array), but it does specify the number of bytes and the number of entries, and for all the data types Laurelin supports, we can exactly infer the number of items by division: the builder calls [Interpretation.numitems](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/Interpretation.java#L15). (There are other types, such as strings, for which a slight overestimate can be inferred; we've been lucky with the metadata ROOT gives us—it wasn't intended for conversion to preallocated arrays.)
   4. If the entry range corresponds to no data, the `Interpretation` can produce an empty `Array`: the builder calls [Interpretation.empty](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/Interpretation.java#L13).
   5. Otherwise, the builder identifies which baskets the `entrystart`, `entrystop` range covers and launches a task for each TBasket. Before forking into tasks, it asks the `Interpretation` to create an empty output array using [Interpretation.destination](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/Interpretation.java#L21). The size of this array rounds up to the nearest TBasket boundaries; it may start before `entrystart` and/or stop after `entrystop`, with the understanding that we will clip off the excess in the finalization step.
   6. Each task (which may be run in parallel in an [Executor](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Executor.html)) calls [Interpretation.fromroot](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/Interpretation.java#L19) to convert one TBasket into an array for just that TBasket. This is the one and only point where ROOT bytes are converted into an array.
   7. Still in the possibly-parallel task, [Interpretation.fill](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/Interpretation.java#L23) is called to copy the single-TBasket array into the destination array.
   8. In uproot, we finish by clipping the excess entries that we got by rounding up to the nearest TBaskets and "finalizing," which means converting `counts` to `offsets` in jagged arrays and other things in more exotic data types like `Double32`. In Laurelin, these steps are postponed until somebody calls [ArrayBuilder.getArray](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L144-L155), to give control to the calling code so that it can perform other tasks between [constructing the ArrayBuilder](https://github.com/spark-root/laurelin/blob/5751a5a109c84cc66d5c461f12e8f41c88cde355/src/main/java/edu/vanderbilt/accre/laurelin/spark_ttree/TTreeColumnVector.java#L39-L52) and [extracting the results with getArray](https://github.com/spark-root/laurelin/blob/5751a5a109c84cc66d5c461f12e8f41c88cde355/src/main/java/edu/vanderbilt/accre/laurelin/spark_ttree/TTreeColumnVector.java#L155-L193). This, for instance, lets TBaskets from different TBranches be read in parallel, filling up the Executor, avoiding serialization points. (Uproot does this with a more complex composition of futures.)
   9. When `TTreeColumnVector` _does_ call `ArrayBuilder.getArray`, this calls the `Interpretation`'s last two steps: [Interpretation.clip](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/Interpretation.java#L25) (to remove excess entries from the rounded-up TBaskets _and_ to remove everything below the desired `rowId`, since we know that in Laurelin), and [Interpretation.finalize](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/Interpretation.java#L27). In uproot, these are only called once, but in Laurelin, they're called for every `getArray`. However, they're very lightweight operations (remember that `JaggedArrayPrep` only calculates `offsets` once).

This may sound like a complex process, but it provides all the hooks for any type of data to be interpreted with the same interface: `ArrayBuilder` knows nothing about data types, and `Interpretations` are stateless tools wielded by the `ArrayBuilder`. It separates the single-TBasket interpretation process from the allocation and filling of a destination, which additionally allows the TBasket reading (and decompression!) to be parallelized. Some steps, like "finalization," are not relevant for many data types, but exists for those that do.

Furthermore, the process can be composed. The `AsJagged` interpretation [contains](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/AsJagged.java#L17) its content's interpretation (for Laurelin, only `AsDtype`, but uproot shows how this can be generalized). Each of these stages, like [AsJagged.fromroot](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/AsJagged.java#L59-L80), does what it needs to do and then calls its [content.fromroot](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/AsJagged.java#L78), passing down the chain.

The `Interpretation` framework has just enough complexity to permit that, significantly reducing the number of special cases that would otherwise have to be handled to cover all combinations of data types (in a columnar way).

## 3. ArrayBuilder

Whereas an `Interpretation` has hooks that each perform one type-aware step, the `ArrayBuilder` controls the process in a type-unaware way.

The `ArrayBuilder` probably shouldn't [live in the array subpackage](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java) because it isn't [an Array subclass](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/Array.java). It's conceptually closer to [the Interpretations](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/interpretation/Interpretation.java), but should probably be up in [the laurelin package](https://github.com/spark-root/laurelin/tree/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin).

`ArrayBuilder` does most of its work in [its constructor](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L59-L142). By this point, we already know the `Interpretation` and `entrystart`/`entrystop` range, so there's no reason not to start reading. (If you want to delay reading, delay constructing the `ArrayBuilder`.)

The `basketEntryOffsets` are a given; they come directly from the TBranch metadata. First, we [perform some sanity checks](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L62-L69), then use them to [determine the first and last TBasket](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L71-L85) touched by the `entrystart`/`entrystop`. Each of these TBaskets will launch a reading task.

We don't need very much information from the TBasket's TKey, just [fKeylen, fLast, and fObjlen](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L17-L27). However, getting this information means seeking to a part of the disk that hasn't been touched (loaded into the OS's VM cache) yet, which is slow enough that you don't want to do it for all TBranches, all TBaskets in the whole file. You want to do it for only those TBranches and TBaskets that are explicitly requested, and we don't know which ones those are until we've inspected the `basketEntryOffsets`, so that's why `ArrayBuilder` requests them [through a callback](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L33-L48).

If we're not going to be looking at any TBaskets at all, we [call Interpretation.empty()](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L94) and leave. Otherwise, we [call those callbacks](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L96-L99) so that we know all the `fKeylen`, `fLast`, and `fObjlen` values. The number of uncompressed bytes for the contents of a TBasket is `fLast - fKeylen`, [which is computed here](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L115). With this and the [also-known numentries](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L109), we can [ask the Interpretation for the number of items](https://github.com/spark-root/laurelin/blob/22cd29bbfddab31afa2fadfe3408463bb1eb4c11/src/main/java/edu/vanderbilt/accre/laurelin/array/ArrayBuilder.java#L116).

If this is a numeric array, the `numitems` is the whole TBasket (i.e. equal to `fObjlen`). If it's a jagged array, the `numitems` corresponds to just the first part of the TBasket. The whole structure is as follows:

```
                                          4 bytes          4 bytes
┌─────────┬────────────────────────────────┬───┬────────────┬───┐
│ TKey    │ content                        │ X │ offsets    │ x │
└─────────┴────────────────────────────────┴───┴────────────┴───┘
          │←        fLast - fKeylen       →│                    │
          │                                                     │
          │←                       fObjlen                     →│
```




