Data for ZoomScape games is stored in KA Archive files. These have various extensions but all have the same format. The files can be extracted with [QuickBMS](https://aluigi.altervista.org/quickbms.htm) using the [Knowledge Adventure](https://aluigi.altervista.org/bms/knowledge_adventure.bms) BMS script, or by using my [kaarchive.py](https://github.com/vanjac/zoomscape-info/blob/main/kaarchive.py) script.

KA Archives are simple directories of files and ZoomScape treats them as such (even allowing paths to nested files). Their extensions label the type of data inside, but this isn't enforced. 

## Extensions

The following archive extensions have been found in ZoomScape games (not including archives used by the related KA Interactive Book engine):

| Archive extensions | Contained file extensions |
|--------------------|---------------------------|
| `.ADL`             | [`.ADL`, `.XMI`](Music)
| `.ARC`             | Generic
| `.BUL`             | [`.BUM`](Command Files)
| `.CFL`             | [`.CMD`](Command Files)
| `.CLL`             | [`.CLK`](Command Files)
| `.CMS`             | [`.CMS`](Images)
| `.CXL`             | [`.CMX`](Images)
| `.EVL`, `.E`       | [`.BUM`, `.CLK`, `.CMD`](Command Files)
| `.IML`, `.I`       | [`.CMP`, `.CUR`, `.IMG`, `.IM2`, `.IM5`](Images)
| `.IMS`             | [`.IMS`](Images)
| `.RLD`             | [`.RLD`, `.XMI`](Music)
| `.SNL`, `.VOL`, `.S` | [`.SND`, `.VOC`](https://moddingwiki.shikadi.net/wiki/VOC_Format)
| `.TXL`, `.T`       | `.TXT`
| `.XML`             | [`.XMI`](Music)
| `.ZAL`             | `.ZA0`
| `.ZSL`, `.Z`       | [`.ZI`](Scape-Description-File), `.ZA0`, [`.CMD`](Command Files)

## File format description

- Files start with the signature string `KA Archive` followed by 10 null bytes
- `0x14` WORD: number of files
- `0x16` Files list (21 bytes each)
    - `+0x00` 13 bytes: name string in 8.3 format with a null terminator (usually with garbage following)
    - `+0x0D` DWORD: offset
    - `+0x11` DWORD: size

[This forum post](https://zenhax.com/viewtopic.php?t=9201) possibly indicates another version of the format?