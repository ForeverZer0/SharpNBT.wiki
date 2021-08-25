While the design of the SharpNBT abstracts these features away where they are never required to be used directly by consumers, they have been made public and included in the API, as they are commonly needed for related projects that SharpNBT may already be used as a component of.

# VarInt and VarLong

Static `VarInt` and `VarLong` classes with a maximum size up to 5 and 10 bytes respectfully, analogous to signed 32-bit and 64-bit integers. The classes provide various methods for reading/writing each to either buffers or streams, and optionally support Zig-zag encoding if needed.

# ZLib Streams

The inclusion of a `ZLibStream` class, with an `Adler32` checksum implementation, capable of reading and writing in ZLib format with headers and post-fixed CRC checksum.

# Extension Methods

The addition of a `SwapEndian` extension method added to `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float`, and `double`. Uses optimized bit-shifting in groups to limit the number of CPU instructions, and avoids the use of the significantly slower `BitConverter.GetBytes` and `Array.Reverse` combination. That method, while easy and quick to get working, is _very_ slow in comparison. Even the `float` and `double` endian swaps use bit-shifting, made possible by reinterpreting their bits as integers, then shifting. All methods are annotated to use aggressive in-lining when possible.

TL;DR: This is likely the most performant way it can be done in a safe context with the C# language and target runtime.