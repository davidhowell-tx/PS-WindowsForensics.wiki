# NTFS (New Technology File System)

## NTFS Volume Boot Record ($Boot file, or MFT entry 7)
https://technet.microsoft.com/en-us/library/cc977221.aspx

| Offset | Length | Value     | Value Format            | Notes |
| ------ | ------ | --------- | ----------------------- | ----- |
| 0      | 3      |           |                         | Assembly Instruction to Jump to boot |
| 3      | 8      | NTFS      | ASCII String            | VBR Signature |
| 11     | 2      |           | Unsigned 16-bit Integer | Bytes per sector |
| 13     | 1      |           |                         | Sectors per cluster |
| 14     | 2      |           | Unsigned 16-bit Integer | Reserved sectors |
| 16     | 5      | 0         |                         | Unused |
| 21     | 1      |           |                         | Media descriptor |
| 22     | 2      | 0         |                         | Unused |
| 24     | 2      |           | Unsigned 16-bit Integer | Sectors per track |
| 26     | 2      |           | Unsigned 16-bit Integer | Number of heads |
| 28     | 4      |           | Unsigned 32-bit Integer | Hidden sectors | 
| 32     | 8      |           |                         | Unused |
| 40     | 8      |           | Unsigned 64-bit Integer | Sectors in Volume |
| 48     | 8      |           | Unsigned 64-bit Integer | Logical cluster number of $MFT |
| 56     | 8      |           | Unsigned 64-bit Integer | Logical cluster number of $MFTMirr |
| 64     | 4      |           | Unsigned 32-bit Integer | File record size |
| 68     | 4      |           | Unsigned 32-bit Integer | Index block size |
| 72     | 8      |           |                         | Volume Serial Number |
| 80     | 4      |           |                         | Checksum |

## Fixup Values
Fixups are used in NTFS for additional reliability. The primary purpose is to act as a method to verify a sector is not bad.
When a large (multi-sector) data structure is present, a fixup array is created. A 2-byte fixup signature is generated, for example 0xDEAD. Each sector in the structure has the fixup signature written to the last 2 bytes of the sector, and the original values are stored in the fixup array. When the data is accessed, it is verified the fixup signatures match the last 2 bytes of each sector before substituting the original data back into its place.
