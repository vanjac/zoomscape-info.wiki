ZoomScape reads images with the extensions `.CMP`, `.CMS`, `.CMX`, `.IMS`, `.IM2`, and `.IM5`. They are compressed with an unknown format, but they can be decompressed using the [T.EXE](https://github.com/vanjac/zoomscape-info/blob/main/T.EXE) "ScapePic" utility included with some games. ([source](https://zenhax.com/viewtopic.php?t=13683)).

The files have the header `LzH2`. (is this related to [LHA](https://en.wikipedia.org/wiki/LHA_(file_format)) compression?)

Using ScapePic the following metadata can be read from image files:
- Type
- Size (pixels)
- Scale (pixels/meter)
- Full colors
- Reduced colors
- Uses fixed colors?
- Uses transparency?
- Is zoomable (has cuts)?
- Compression factor
