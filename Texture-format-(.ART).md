The ART format is a container for DXT-encoded images.

* `uint16` image count
* `uint32[image count]` pointers to images
* Images:
  * `uint32` magic (GXTX)
  * `uint16` width
  * `uint16` height
  * `uint32` image data size
  * `uint16` unknown?
  * `uint16` compression type (DXT version)
  * `uint16[data size]` image data

[A pattern is available for ImHex following a C-style syntax here.][1]

[1]: https://github.com/stashymane/ct3tweaks/blob/master/docs/art.hexpat