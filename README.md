
# Famicom AoROM PCB (iNES Mapper 007)

![Front](assets/front_aorom.png)
![Front](assets/back_aorom.png)


An open-source printed circuit board (PCB) design for 60-pin Nintendo Famicom cartridges utilizing the **AoROM** (Mapper 7) discrete logic configuration. 

## 🎮 Overview
AoROM is a discrete logic cartridge board famously used in games developed by Rare (such as *Battletoads*, *Wizards & Warriors*, and *R.C. Pro-Am*). It features 32 KB PRG-ROM bank switching, 8 KB of CHR-RAM, and single-screen mirroring controlled via software.

This repository provides all necessary files to manufacture and assemble your own 60-pin Famicom AoROM boards for homebrew development, testing, or cartridge reproductions.

## 🛠️ Fabrication & Assembly Notes
* **Board Thickness:** **1.2 mm** is strongly recommended for Famicom cartridge slots (standard 1.6 mm PCBs can be too tight and risk damaging the console's 60-pin connector).
* **Components:** Make sure to include a `0.1 µF` decoupling capacitor near each IC.

## Important Usage Disclaimer

This project, including all design files, documentation, and assets, is strictly provided for **non-commercial, personal use only**. The reproduction, distribution, or sale of the assembled hardware, PCBs, or associated assets for profit is expressly prohibited. 

All intellectual property rights, including the game ROM data, characters, and logos, remain the sole property of **SEGA Corporation**. This repository **does not host or distribute** any copyrighted ROM files.
