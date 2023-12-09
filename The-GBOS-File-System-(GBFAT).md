NOTES:
ZealFS will be considered in the future
I am also considering dropping the name down to 4 characters, this way the FAT will only take up 2KB. I really want to have at least an 8 char file number.  

GBOS’  default filesystem offers a mix of customization and simplicity using a modified version of the FAT file system.

The FAT (File Allocation Table) is stored at the very beginning of bank 0.
Each entry in the FAT is 16 bytes. 

The FAT will only take up a max of 4KB; this leaves enough space for 256 file/folder entries. 

SRAM will be divided into 256-byte blocks for 500 blocks on a 128-kb SRAM chip.
This is ~484 blocks if we subtract the size of the FAT.

Any file that goes past block 125 in its own bank is flagged, so when reading, the kernel knows to check for the end of a bank.

FAT format:
| Flags      | File Size (in blocks) | File type | File Name | (Optional) Icon |
| --- | --- | --- | --- | --- |
| 1 byte      | 1 byte  | 1 byte  | 13 bytes | 1 byte - read desc |
| 0. - read permission
1. - write permission
2. - execute permission
3. - hidden
4. - multi-bank
5. - compressed
6. - custom icon
7. - custom/redundant      | 1 block is 256 bytes      |  $00 - empty
$01 - Folder
$02 - Text
$03 - Image
$04 - Program
$05 - Variable | Anything not on this list will be compared to an external table defined in a system directory
No different cases
A-Z
0-9 | This allows for 2.3107896 E+9
Different file names | This leads to an image file in the FAT. 

this image will be used for the icon of the file.

If this is enabled in the flags, the kernel will use the last byte of the filename as the Icon FAT index. |


| Flags | File Size (in blocks) | File Type | File Name                    | (Optional) Icon FAT Index |
|-------|------------------------|-----------|------------------------------|---------------------------|
| 1 byte| 1 byte                 | 1 byte    | 13 bytes                     | 1 byte - READ DESC        |

### Flags:

- 0 - read permission
- 1 - write permission
- 2 - execute permission
- 3 - hidden
- 4 - multi-bank
- 5 - compressed
- 6 - custom icon
- 7 - custom/redundant

### Additional Information:

- 1 block is 256 bytes
- $00 - empty
- $01 - Folder
- $02 - Text
- $03 - Image
- $04 - Program
- $05 - Variable

### Note:

Anything not on this list will be compared to an external table defined in a system directory. No different cases (A-Z, 0-9).

This allows for 2.3107896 E+9 different file names. This leads to an image file in the FAT.

If this is enabled in the flags, the kernel will use the last byte of the filename as the Icon FAT index.


Folders are simply files that link to a table and uses a separate DAT file system. 
Folders are links to other files; folders can store a max of 256 files, however, this limit can never be reached because of the FAT table limit.

DAT (Directory Allocation Table) format:
FAT index
1 byte
The spot in the FAT table to reference for data

