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
A resident attribute is an attribute whose content is stored within the MFT File record itself.In order to track the location of the attribute's data, since the data is within the record the attribute header only needs to record the offset and length of the data.

| Offset | Length | Value Format            | Notes |
| ------ | ------ | ----------------------- | ----- |
| 0      | 4      | Decimal Value           | Attribute Type ID |
| 4      | 4      | Unsigned 32-bit Integer | Attribute Length |
| 8      | 1      |                         | Non-resident flag |
| 9      | 1      | Decimal value           | Length of Attribute Name (not the same as the file/folder name) |
| 10     | 2      | Unsigned 16-bit Integer | Offset to attribute name |
| 12     | 2      |                         | Flags |
| 14     | 2      |                         | Attribute ID |
| 16     | 4      | Unsigned 32-bit Integer | Attribute's Content size |
| 20     | 2      | Unsigned 16-bit Integer | Offset to Attribute's Content |

### Non-Resident Attribute Header
A non-resident attribute is an attribute whose content is stored in another location on the disk. In order to track the location of the attribute's data, the non-resident attribute header uses a run-list, also known as data runs, which tells the cluster location(s) of the data, and the cluster length(s) at that location. Multiple entries will exist for fragmented files. 

| Offset | Length | Value Format            | Notes |
| ------ | ------ | ----------------------- | ----- |
| 0      | 4      | Decimal Value           | Attribute Type ID |
| 4      | 4      | Unsigned 32-bit Integer | Attribute Length |
| 8      | 1      |                         | Non-resident flag |
| 9      | 1      | Decimal value           | Length of Attribute Name (not the same as the file/folder name) |
| 10     | 2      | Unsigned 16-bit Integer | Offset to attribute name |
| 12     | 2      |                         | Flags |
| 14     | 2      |                         | Attribute ID |
| 16     | 8      | Unsigned 64-bit Integer | Starting Virtual Cluster Number of the runlist |
| 24     | 8      | Unsigned 64-bit Integer | Ending Virtual Cluster Number of the runlist |
| 32     | 2      | Unsigned 16-bit Integer | Offset to run list |
| 34     | 2      |                         | Compression unit size |
| 36     | 4      |                         | Padding |
| 40     | 8      | Unsigned 64-bit Integer | Allocated size of attribute's content |
| 48     | 8      | Unsigned 64-bit Integer | Actual size of attribute's content |
| 56     | 8      | Unsigned 64-bit Integer | Initialized size of attribute's content |

### Run List
The run list is an array of data runs.  Each entry describes a cluster location, and a cluster length of data allocated to the attribute.

| Offset | Length       | Value Format  | Notes |
| ------ | ------------ | ------------- | ----- |
| 0      | 1/2 (nibble) | Decimal Value | Length of Run Offset |
| 1/2    | 1/2 (nibble) | Decimal Value | Length of Run Length |
| 1      |              | Decimal Value | Run Length (Length of the data in Clusters) |
|        |              | Decimal Value | Run Offset (Cluster offset to the data) |

