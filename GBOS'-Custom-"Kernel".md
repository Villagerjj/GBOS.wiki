### Notices

after seeing https://github.com/decrazyo/lng-fds LUnix getting ported to the Famicom, I might move that kernel over to this project, that would probably remove most of the ASM work from this project. 

## Overview

The kernel is a critical component of the OS and is stored in ROM. It serves multiple functions, including handling I/O requests, managing filesystem access, and acting as the bootloader.

## Initialization Sequence

1. **Perform Basic GB Startup:**
   - Initiates the basic startup procedures for the Game Boy.

2. **Initialize Default Graphics:**
   - Sets up default graphics settings.

3. **Check GBC Flag:**
   - Checks if the system is a Game Boy Color (GBC). If true, sets a flag in WRAM.

4. **Check SRAM for Boot File:**
   - Searches SRAM for the boot file using the default GBFAT format. If not found, performs a quick format on SRAM.

5. **Enable Fast Mode (if GBC and MBC5):**
   - If the system is a Game Boy Color and has an MBC5 cartridge, enables fast mode.

## Kernel Functions

### Quick Format

- **Description:**
  - Scans the drive by testing to see how many banks are on the cartridge.
  - Keeps track of the number of banks and multiplies the number of banks by 32 to get the size of the cartridge in KBs.
  - Writes this data to the `boot.var` file.

- **Procedure:**
  1. Determine the number of banks on the cartridge.
  2. Calculate the size of the cartridge in KBs (number of banks * 32).
  3. Write this information to the `boot.var` file.

This quick format is performed when the kernel checks SRAM for the boot file and doesn't find it.

### Note

- The kernel handles I/O requests and file system access, providing a crucial interface between the file system and the operating system.
- Additionally, the kernel acts as the bootloader, initializing essential system components during startup.