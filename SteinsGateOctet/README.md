# Steins;Gate Octet of Shifting Space Binary Templates

This folder contains binary templates for STEINS;GATE Octet of Shifting Space (Steam) game files. The game uses the KiriKiri Z engine, so they can be a starting point for other KiriKiri games with unencrypted archives.

## Templates

- **SteinsGateOctet_XP3.bt** - Parses KiriKiri XP3 archive files (.xp3): header and index block. It also parses a decompressed index: the name, sizes, segments and Adler-32 checksum of each file.

## Decompressed index

The index of an archive is one zlib stream. To see the list of files, write the decompressed index to its own file and open that file:

```python
import struct, sys, zlib
d = open(sys.argv[1], "rb").read()
p = struct.unpack_from("<Q", d, 11)[0]
size = struct.unpack_from("<Q", d, p + 1)[0]
open(sys.argv[2], "wb").write(zlib.decompress(d[p + 17:p + 17 + size]))
```
