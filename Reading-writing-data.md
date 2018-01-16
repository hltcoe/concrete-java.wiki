# Reading data

## .tar.gz files

Concrete data is frequently distributed via `.tar.gz` files of `Communication`s. These can be large, so it's best to stream over them via an `Iterator` or similar.

A `.tar.gz` file of `Communication`s can be read in as follows:

```java
import java.io.BufferedInputStream;
import java.io.InputStream;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.Files;

import edu.jhu.hlt.concrete.Communication;
import edu.jhu.hlt.concrete.serialization.iterators.TarGzArchiveEntryCommunicationIterator;

Path p = Paths.get("/some/comms/archive.tar.gz");
try (InputStream in = Files.newInputStream(p);
    BufferedInputStream bin = new BufferedInputStream(in);
    TarGzArchiveEntryCommunicationIterator iter = new TarGzArchiveEntryCommunicationIterator(bin);) {
  while (iter.hasNext()) {
    Communication c = iter.next();
    // use c
  }
}
```

# Writing data

## `TarArchiver`

Similarly, large corpora might be distributed via `.tar.gz` files.

The `TarArchiver` class can be used to easily map `Communication`s into a `.tar` archive. Optionally, a compressed output stream can wrap this for compression.

Example code to write to a compressed `tar` file:

```java
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.Files;
import java.io.BufferedOutputStream;
import java.io.OutputStream;

import edu.jhu.hlt.acute.archivers.tar.TarArchiver;
import edu.jhu.hlt.concrete.Communication;
import edu.jhu.hlt.concrete.serialization.archiver.ArchivableCommunication;

import org.apache.commons.compress.compressors.gzip.GzipCompressorOutputStream;

Path output = Paths.get("to/your/output");
try (OutputStream os = Files.newOutputStream(output);
    BufferedOutputStream bout = new BufferedOutputStream(os);
    GzipCompressorOutputStream gout = new GzipCompressorOutputStream(bout);
    TarArchiver arch = this.ingesterParams.getArchiver();) {
  Communication thatYouMade = ...
  arch.addEntry(new ArchivableCommunication(thatYouMade));
}
```