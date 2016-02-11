# NTFS MFT Records
The Master File Table tracks everything in a file record. Even the MFT itself has a file record that tells you the location(s) on disk.  The MFT record includes a header with some information regarding used and allocated sizes, offsets to fixup values and attributes, flags designating whether the record is a file or directory, and whether it is in-use or deleted, etc.  All other information is stored within an attribute. 

## MFT File Record Header
| Offset | Length | Value     | Value Format            | Notes |
| ------ | ------ | --------- | ----------------------- | ----- |
| 0      | 4      | FILE      | ASCII String            | Signature |
| 4      | 2      |           | Unsigned 16-bit Integer | Offset to fixup array |
| 6      | 2      |           | Unsigned 16-bit Integer | Number of fixup array entries |
| 8      | 8      |           | Unsigned 64-bit Integer | $LogFile sequence number |
| 16     | 2      |           |                         | Sequence Value |
| 18     | 2      |           | Unsigned 16-bit Integer | Link count |
| 20     | 2      |           | Unsigned 16-bit Integer | Offset to First Attribute |
| 22     | 2      |           |                         | Flags (File/Directory and Deleted/In-Use) |
| 24     | 4      |           | Unsigned 32-bit Integer | Used size of this MFT record |
| 28     | 4      |           | Unsigned 32-bit Integer | Allocated size of this MFT record |
| 32     | 8      |           | Unsigned 64-bit Integer | File reference to base record |
| 40     | 2      |           | Unsigned 16-bit Integer | Next Attribute ID (should tell you the number of current attributes) |
| 42     | 2      |           |                         | Padding |
| 44     | 4      |           | Unsigned 32-bit Integer | MFT record number |
| 48     |        |           |                         | Fixup array (if exists), then attribute array |

## Fixup Values
Fixups are used in NTFS for additional reliability. The primary purpose is to act as a method to verify a sector is not bad.
When a large (multi-sector) data structure is present, a fixup array is created. A 2-byte fixup signature is generated, for example 0xDEAD. Each sector in the structure has the fixup signature written to the last 2 bytes of the sector, and the original values are stored in the fixup array. When the data is accessed, it is verified the fixup signatures match the last 2 bytes of each sector before substituting the original data back into its place.

## Attributes
There are a number of different attribute types, and each type has its own data structure. Each attribute entry has an attribute header that tracks certain information, such as the attribute type, offset or cluster location(s) of the attribute data, length of the attribute data, resident/non-resident flag, other flags, etc. Resident and Non-resident attributes have slightly different headers.

### Resident Attribute Header
| Offset | Length | Value Format            | Notes |
| ------ | ------ | ----------------------- | ----- |
| 0      | 4      | Decimal Value           | Attribute Type ID |
| 4      | 4      | Unsigned 32-bit Integer | Attribute Length |
| 8      | 1      |                         | Non-resident flag |
| 9      | 1      | Decimal value           | Length of Attribute Name (not the same as the file/folder name) |
| 10     | 2      | Unsigned 16-bit Integer | Offset to attribute name |
| 12     | 2      |                         | Flags |

### Non-Resident Attribute Header
| Offset | Length | Value Format            | Notes |
| ------ | ------ | ----------------------- | ----- |
| 0      | 4      | Decimal Value           | Attribute Type ID |
| 4      | 4      | Unsigned 32-bit Integer | Attribute Length |
| 8      | 1      |                         | Non-resident flag |
| 9      | 1      | Decimal value           | Length of Attribute Name (not the same as the file/folder name) |
| 10     | 2      | Unsigned 16-bit Integer | Offset to attribute name |
| 12     | 2      |                         | Flags |