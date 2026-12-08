# Tedd.CircularBufferStream

A non-seekable, in-memory producer/consumer `Stream` built on
`System.IO.Pipelines`. Use it to transfer bytes from a writer to a reader
without a temporary file. Reads can wait asynchronously for data.

## Install

```sh
dotnet add package Tedd.CircularBufferStream
```

## Example

```csharp
using System;
using System.IO;
using System.Text;
using Tedd;

using var stream = new CircularBufferStream();
var input = Encoding.UTF8.GetBytes("Hello, pipeline!");
await stream.WriteAsync(input, 0, input.Length);

var output = new byte[input.Length];
for (int offset = 0; offset < output.Length;)
{
    int read = await stream.ReadAsync(output, offset, output.Length - offset);
    if (read == 0) throw new EndOfStreamException();
    offset += read;
}
Console.WriteLine(Encoding.UTF8.GetString(output));
```

The default constructor creates a pipe. You can also provide your own
`Pipe` or `PipeOptions` to control allocation and backpressure.
As with other streams, a read is not guaranteed to fill the entire buffer.
The byte-array overloads support both target frameworks. Seeking and length
are not supported; this is a data transfer stream, not persistent storage.
Coordinate reader and writer lifetimes, and use the underlying pipe's writer
completion to signal end-of-stream when needed.

Targets .NET Standard 2.0 and .NET 6.

[NuGet package](https://www.nuget.org/packages/Tedd.CircularBufferStream) |
[Source](https://github.com/tedd/Tedd.CircularBufferStream)

## License

[Apache License 2.0](LICENSE).
