# Welcome to the GBOS Wiki!

**NOTICE:** This wiki is a work in progress. Development will commence after the basic functionality of the OS is thoroughly planned.

## Project Goals

The goals of the GBOS project are as follows:

1. **Learn How an OS Works:**
   - my first goal is to actually learn how a kernel works, and then remove as much unneeded functionality as possible 

2. **Create a Scale-able System:**
   - my next goal is to make this OS adapt to different types of MBC (Memory Bank Controller) cartridges, to make full use of both system memory, and cartridge memory

3. **Design an Efficient and Customizable File System:**
   - my third goal is to develop a file system that is both efficient in storage usage and also provides customization.

4. **Implement Easy Program Downloads:**
   - my final, maybe not so important goal, is to make a program that uses a USB-GB link cable for downloading and installing new programs onto the OS.

## Basic Structure

In order of most privileged to least:

1. **Kernel:**
   - Handles I/O requests, filesystem access, and serves as the bootloader.

2. **Shell:**
   - Provides an interface for user interaction and command execution.

3. **Apps/Utilities/Programs:**
   - Houses various applications, utilities, and programs.

## Features

- **Basic FAT Based File System:**
  - Support for directories, file names, permissions, and custom icons.

**NOTICE:** This documentation is continually evolving as the project progresses. Stay tuned for updates!

---
