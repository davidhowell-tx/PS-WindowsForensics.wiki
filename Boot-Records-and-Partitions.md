# The Master Boot Record
Sector 0 on a Hard Drive contains the Master Boot Record, which provides information about partitions and their location on the drive, and any partitions with bootable operating systems so the OS can be loaded.

## Sector 0 Data Structure (Master Boot Record)
| Offset | Length | Value | Value Format             | Notes |
| ------ | ------ | ===== |------------------------- | ----- |
| 0      | 440    |       |                          | Bootstrap code |
| 440    | 4      |       | Hexadecimal String       | Drive Signature |
| 444    | 2      | 00 00 |                          |  |
| 446    | 64     |       | See Partion Entry Format | Partition Table |
| 510    | 2      | 55 AA | Hexadecimal              | End of MBR Marker |

# MBR Partition Table
The MBR Partition Table, created in the 1980s, has been the standard partition table for hard drives for a very long time. There are limitations with this partitioning scheme, as the 32-bit integers for storing partition sizes only allow for up to 2TB in a single partition (2^32 x 512 byte sector size = 2TB)

## MBR Partition Entry
Offsets are shown from the start of the partition entry
| Offset | Length | Value    | Value Format            | Notes |
| ------ | ------ | -------- | ----------------------- | ----- |
| 0      | 1      | 00 or 80 |                         | Is Bootable Flag. 80 means bootable |
| 1      | 1      |          | Decimal Value           | Starting Head |
| 2      | 6/8    |          | Decimal Value           | Starting Sector. Lower 6 bits |
| 2      | 1 2/8  |          | Decimal Value           | Starting Cylinder |
| 4      | 1      |          |                         | Partition Type |
| 5      | 1      |          | Decimal Value           | Ending Head |
| 6      | 6/8    |          | Decimal Value           | Ending Sector |
| 6      | 1 2/8  |          | Decimal Value           | Ending Cylinder |
| 8      | 4      |          | Unsigned 32-bit Integer | Relative Start Sector |
| 12     | 4      |          | Unsigned 32-bit Integer | Total Sectors |

## Extended Boot Record
The MBR Partition Table only allows for 4 partition entries, which is not always sufficient. In order to accommodate additional partition entries, the extended boot record is used.
When more than 4 partitions are added, an additional sector is allocated to storing an Extended Boot Record. This sector has the same format as the Master Boot Record without information stored in the first 446 bytes. Only the first 2 slots of the partition table are used.

TODO Add additional information regarding extended boot record, and methodology on how to parse this data.


# GUID Partition Table
The GUID Partition Table is the answer to MBR Partition Table limitations. 