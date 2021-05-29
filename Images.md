ZoomScape uses a common image format with various extensions (`.CMP`, `.CMS`, `.CMX`, `.CUR`, `.IMG`, `.IMS`, `.IM2`, `.IM5`). They use an unknown compression scheme, but they can be decompressed using the [T.EXE](https://github.com/vanjac/zoomscape-info/blob/main/T.EXE) "ScapePic" utility included with some games. ([source](https://zenhax.com/viewtopic.php?t=13683)).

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
