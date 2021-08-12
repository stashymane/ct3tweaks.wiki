The ART format is a container for DXT-encoded images.

* `uint16` image count
* `uint32[image count]` pointers to images (should always point to the next magic header)
* Images:
  * `uint32` magic (GXTX)
  * `uint16` width
  * `uint16` height
  * `uint32` image data size
  * `uint32` compression type
  * `uint16[data size]` image data

Compression types seen so far are DXT1, DXT3, A8R8G8B8, A4R4G4B4, R5G6B5 & A1R5G5B5.

[A pattern is available for ImHex following a C-style syntax here.][1]

[1]: https://github.com/stashymane/ct3tweaks/blob/master/docs/art.hexpat