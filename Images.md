ZoomScape uses a common image format with various extensions (`.CMP`, `.CMS`, `.CMX`, `.IMG`, `.IMS`, `.IM2`, `.IM5`). They use an unknown compression scheme, but they can be inspected and decompressed using the [T.EXE](https://github.com/vanjac/zoomscape-info/blob/main/T.EXE) "ScapePic" utility included with some games. ([source](https://zenhax.com/viewtopic.php?t=13683)).

The files have the header `LzH2`. (is this related to [LHA](https://en.wikipedia.org/wiki/LHA_(file_format)) compression?)

Using ScapePic the following metadata can be read from image files:
- Type (eg. "Image", "Mouse-driven movie", "Cursor")
- Size (pixels)
- Scale (pixels/meter)
- Full colors
- Reduced colors
- Uses fixed colors?
- Uses transparency?
- Is zoomable (has cuts)?
- Compression factor

"Type specific information" is also available depending on the type (see below).

## Cursor

"Cursor" files are mouse cursor bitmaps. Typically uses the extension `.CUR`.

Additional metadata:
- Hot spot

## Movie

"Movie" files are animated images with multiple frames (audio data is stored separately). Typically uses the extension `.MOL`.

A special type of movie is a "mouse-driven movie", which is controlled by moving the mouse.

Additional metadata:
- \# of frames
- Has 'spot sound' markers?
- First image
- Swap X and Y motion?
- Mouse ratio
- Milliseconds per frame (when played as a movie)
