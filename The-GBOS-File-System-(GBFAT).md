### Notices
ZealFS will be considered in the future.

Consideration is given to dropping the max file name down to 4 characters, making the FAT take up only 2KB. However, my goal is to have at least an 8-char file number. I could make a separate file system that offers very little customization, all in the name of speed.

## Introduction

GBOS’ default file system provides a mix of customization and simplicity, using a modified version of the FAT file system.

## File System Overview

- The FAT (File Allocation Table) is stored at the very beginning of bank 0.
- Each entry in the FAT is 16 bytes.
- The FAT will only take up a max of 4KB, leaving enough space for 256 file/folder entries.

## SRAM Configuration

- SRAM is divided into 256-byte blocks for 500 blocks on a 128-kb SRAM chip.
- This is approximately 484 blocks if we subtract the size of the FAT.

## Block Handling

- Any file that goes past block 125 in its own bank is flagged, indicating the kernel to check for the end of a bank.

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
