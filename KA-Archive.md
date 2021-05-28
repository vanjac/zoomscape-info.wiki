Data for ZoomScape games is stored in KA Archive files. These have various extensions but all have the same format. The files can be extracted with [QuickBMS](https://aluigi.altervista.org/quickbms.htm) using the [Knowledge Adventure](https://aluigi.altervista.org/bms/knowledge_adventure.bms) BMS script, or by using my [kaarchive.py](https://github.com/vanjac/zoomscape-info/blob/main/kaarchive.py) script.

File format description:

- Files start with the signature string `KA Archive` followed by 10 null bytes
- `0x14` WORD: number of files
- `0x16` Files list (21 bytes each)
    - `+0x00` 13 bytes: name string in 8.3 format with a null terminator (usually with garbage following)
    - `+0x0D` DWORD: offset
    - `+0x11` DWORD: size
