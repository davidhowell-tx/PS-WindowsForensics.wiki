# NTFS (New Technology File System)

## NTFS Volume Boot Record

| Offset | Length | Value     | Value Format            | Notes |
| ------ | ------ | --------- | ----------------------- | ----- |
| 0      | 3      |           |                         | Jump Instruction |
| 3      | 8      | NTFS      | ASCII String            | VBR Signature |
| 11     | 2      |           | Unsigned 16-bit Integer | Bytes per sector |
| 13     | 1      |           |                         | logical sectors per cluster |
| 14     | 2      |           | Unsigned 16-bit Integer | Reserved logical sectors |
| 16     | 1      |           |                         | Number of FATs |
| 17     | 2      |           | Unsigned 16-bit Integer | Root directory entries |
| 19     | 2      |           | Unsigned 16-bit Integer | Total logical sectors |
| 21     | 1      |           |                         | Media descriptor |
| 22     | 2      |           | Unsigned 16-bit Integer | Logical sectors per FAT |
| 24     | 2      |           | Unsigned 16-bit Integer | Physical sectors per track |
| 26     | 2      |           | Unsigned 16-bit Integer | Number of heads |
| 28     | 4      |           | Unsigned 32-bit Integer | Hidden sectors | 
| 32     | 4      |           | Unsigned 32-bit Integer | Large total logical sectors |
| 36     | 1      |           |                         | Physical Drive Number |
| 37     | 1      |           |                         | Flags |
| 38     | 1      |           |                         | Extended boot signature |
| 39     | 1      |           |                         | Reserved |
| 40     | 8      |           | Unsigned 64-bit Integer | Sectors in Volume |
| 48     | 8      |           | Unsigned 64-bit Integer | MFT first cluster number |
| 56     | 8      |           | Unsigned 64-bit Integer | MFT mirror first cluster number |
| 64     | 4      |           | Unsigned 32-bit Integer | MFT record size |
| 68     | 4      |           | Unsigned 32-bit Integer | Index block size |
| 72     | 8      |           |                         | Volume Serial Number |
| 80     | 4      |           |                         | Checksum |

## Fixup Values
Fixups are used in NTFS for additional reliability. The primary purpose is to act as a method to verify a sector is not bad.
When a large (multi-sector) data structure is present, a fixup array is created. A 2-byte fixup signature is generated, for example 0xDEAD. Each sector in the structure has the fixup signature written to the last 2 bytes of the sector, and the original values are stored in the fixup array. When the data is accessed, it is verified the fixup signatures match the last 2 bytes of each sector before substituting the original data back into its place.
