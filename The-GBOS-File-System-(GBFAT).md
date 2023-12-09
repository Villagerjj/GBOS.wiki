### Notices
ZealFS will be considered in the future.

Consideration is given to dropping the max file name down to 4 characters, making the FAT take up only 2KB. However, my goal is to have at least an 8-char file number. I could make a separate file system that offers very little customization, all in the name of speed and compression.

## Introduction

GBOS’ default file system provides a mix of customization and simplicity, using a modified version of the FAT file system.

## File System Overview

- The FAT (File Allocation Table) is stored at the very beginning of bank 0.
- Each entry in the FAT is 16 bytes.
- The FAT will only take up a max of 4KB, leaving enough space for 256 file/folder entries.

### SRAM Configuration

SRAM (Static Random-Access Memory) is utilized in GBOS to store data, and it's organized into blocks. Each block is 256 bytes in size.

### Block Calculation

#### Total Blocks on SRAM

One example scenario involves having 500 blocks on a 128-kilobyte SRAM chip. To calculate the total number of blocks, you can use the following formula:

\[ \text{Total Blocks} = \frac{\text{SRAM Size}}{\text{Block Size}} \]

In the given example:

\[ \text{Total Blocks} = \frac{128 \, \text{KB}}{256 \, \text{bytes}} \]

\[ \text{Total Blocks} = 500 \, \text{blocks} \]

#### Blocks Reserved for FAT

In GBOS, a portion of SRAM is reserved for the File Allocation Table (FAT), which is a crucial data structure for managing files and directories. Let's say, for instance, that the FAT requires 16 blocks. This value may vary based on your specific implementation.

#### Effective Data Blocks

After reserving blocks for the FAT, the effective number of blocks available for data storage can be calculated:

\[ \text{Effective Data Blocks} = \text{Total Blocks} - \text{Blocks Reserved for FAT} \]

In the given example:

\[ \text{Effective Data Blocks} = 500 \, \text{blocks} - 16 \, \text{blocks} \]

\[ \text{Effective Data Blocks} = 484 \, \text{blocks} \]

### Block Usage and File System

In the GBOS file system, files are allocated in these blocks. The kernel keeps track of file positions within these blocks, and additional considerations, such as flagging when a file extends past block 125 in its own bank, are implemented for efficient file management.

Understanding the block configuration is essential for managing storage and ensuring the seamless functioning of the GBOS file system.

This block handling mechanism allows for efficient data storage and retrieval, contributing to the overall functionality of GBOS.


## FAT Format

The FAT format includes the following fields:

1. Flags (1 byte)
2. File Size (in blocks, 1 byte)
3. File type (1 byte)
4. File Name (13 bytes)
5. Optional Icon FAT index (1 byte - READ DESC)

### Flags:

- 0 - read permission
- 1 - write permission
- 2 - execute permission
- 3 - hidden
- 4 - multi-bank
- 5 - compressed
- 6 - custom icon
- 7 - custom/redundant

### File Types:

- $00 - empty
- $01 - Folder
- $02 - Text
- $03 - Image
- $04 - Program
- $05 - Variable

Anything not on this list will be compared to an external table defined in a system directory (No different cases, A-Z, 0-9). 

### File Names:
There is a max of 13 characters per file name, this drops down to 12 if using a custom icon.
if no custom icon is provided, the default icon for that file type will be used.
This allows for 2.3107896 E+9 different file names.

### Icon FAT index:
If enabled in the flags, the kernel will use the last byte of the filename as the Icon FAT index. This leads to an image file in the FAT, which will be used for the icon of the file. this drops the max chars of the file name down to 12.

## Folders

Folders are simply files that link to a table and use a separate DAT file system. Folders are links to other files; they can store a maximum of 256 files, although this limit can never be reached due to the FAT table limit.

## DAT (Directory Allocation Table) Format

The DAT format includes the following field:

1. FAT index (1 byte) - The spot in the FAT table to reference for data
