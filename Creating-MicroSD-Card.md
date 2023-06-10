### Prerequisites
* Python3 installed
* Python Pillow installed
* Nintendo Entertain System Compatible ROMS
* Etcher (or another image writing program)

### Using the nes2img.py Utility
1. Download the nestang repository from [Nestang](https://github.com/nand2mario/nestang.git), and extract the zip file to a computer that has Python3 installed or clone the repository with git.
2. Legally obtain NES ROMs and save them on the computer where Python3 is installed.
3. Utilize the nes2img.py script to generate an IMG file suitable for writing to a microSD card using Etcher.

Examples:
* Adding a single file
```
user@machine [tools]$ python3 nes2img.py -o /tmp/single.img /tmp/roms/homebrew_1.nes 
/tmp/roms/homebrew_1.nes
Number of menu pages: 1
Done.
user@machine [tools]$ 
```
* adding multiple files
```
user@machine [tools]$ python3 nes2img.py -o /tmp/multiple.img /tmp/roms/homebrew_1.nes /tmp/roms/homebrew_2.nes /tmp/roms/homebrew_3.nes
/tmp/roms/homebrew_1.nes
/tmp/roms/homebrew_2.nes
/tmp/roms/homebrew_3.nes
Number of menu pages: 1
Done.
user@machine [tools]$
```
* adding an entire directory
```
user@machine [tools]$ python3 nes2img.py -o /tmp/directory.img $(find /tmp/roms -type f)
/tmp/roms/homebrew_1.nes
/tmp/roms/homebrew_4.nes
/tmp/roms/homebrew_2.nes
/tmp/roms/homebrew_3.nes
/tmp/roms/homebrew_5.nes
Number of menu pages: 1
Done.
user@machine [tools]$ 
```

Write the .img file to a microSD card with Etcher (or other suitable program).

#### NOTES:
* The ROMs are written in the order they are passed to the script and are not automatically sorted alphabetically.  They will be displayed in that order in the menu.
* To ensure the proper execution of nes2img.py, it is necessary to run the command from within the tools directory, as it relies on other Python libraries imported from that specific location.
* Please be aware that Etcher might display a warning message indicating that the IMG file is not bootable. This behavior is expected since the microSD card image is intended solely for storing ROMs and does not serve as a bootable system.