# Commodore 64 ROM Set - USA/Europe Collection

This repository contains a comprehensive collection of Commodore 64 ROM images, cartridges, and disk images from the USA and Europe regions. The collection includes games, utilities, programming languages, BIOS/firmware files, and productivity software for the Commodore 64 computer system.


![commodore-64-romset-us Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (Source)"]
        UI["Root Entry"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["Expert, The (USA, Europe) (Program), Calc Result - The Spread Sh"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["Local Runtime"]
        Audit["[AUDIT] No CI/CD workflow (.github/workflows)"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>

## Overview

- **Total Files**: 300 ROM/cartridge/disk images
- **File Formats**: .crt, .d64, .bin, .t64, .u2, .u3, .u4, .u5, .ua2, .ub3, .ub4, .102
- **Regions**: USA, Europe, World (Japan)
- **Purpose**: Emulation and preservation of Commodore 64 software

## File Format Technical Details

### Cartridge Files (.crt)
Commodore 64 cartridge ROM images used for games, utilities, and programming languages. These files contain the complete cartridge data including header information and ROM contents.

- **8KB cartridges**: 8,272 bytes (8KB + header)
- **16KB cartridges**: 16,464 bytes (16KB + header)
- **32KB cartridges**: 32,896 bytes (32KB + header)
- **64KB cartridges**: 65,664 or 65,728 bytes (64KB + header)
- **128KB cartridges**: 131,392 bytes (128KB + header)
- **512KB cartridges**: 525,376 bytes (512KB + header)

### Disk Images (.d64)
Commodore 64 disk image files representing 5.25" floppy disks (170KB capacity). These contain complete disk contents including directory structure and file data.

- **Standard size**: 174,848 bytes (170KB formatted)

### Binary Files (.bin)
Raw binary ROM images without cartridge headers. Used for simple ROM dumps and utility cartridges.

- **Sizes vary**: 4KB to 32KB depending on content

### Tape Images (.t64)
Commodore 64 tape image files representing cassette tape data.

- **Size**: 91,001 bytes (variable depending on tape content)

### ROM Chip Files (.u2, .u3, .u4, .u5, .ua2, .ub3, .ub4, .102)
Individual ROM chip dumps from Commodore hardware. These are raw dumps of specific ROM chips used in the C64 system and disk drives.

- **.u2, .u3, .u4, .u5**: Standard ROM chip formats (8KB-32KB)
- **.ua2**: Alternative ROM chip format (16KB)
- **.ub3, .ub4**: Disk drive ROM chip formats (8KB)
- **.102**: Specific ROM chip format (32KB)

## Emulator Usage Instructions

### VICE (Versatile Commodore Emulator)

VICE is the most popular and accurate Commodore 64 emulator available for multiple platforms.

#### Loading Cartridge Files (.crt)
1. Open VICE and start the C64 emulator (x64)
2. Go to **File > Attach cartridge image...**
3. Select the .crt file from this collection
4. The cartridge will be automatically loaded and ready to use
5. Reset the emulator if needed (**File > Hard reset**)

#### Loading Disk Images (.d64)
1. Open VICE and start the C64 emulator (x64)
2. Go to **File > Attach disk image...**
3. Select the .d64 file from this collection
4. The disk will be mounted as device 8
5. Type `LOAD "$",8` to view the disk directory
6. Type `LOAD "PROGRAMNAME",8,1` to load a program

#### Attaching BIOS Files
VICE includes built-in BIOS files, but you can use the BIOS files from this collection:
1. Go to **Settings > ROM images...**
2. Select the appropriate BIOS files from the [BIOS] folders
3. For C64 BIOS: Use files from `[BIOS] Commodore 64 (USA, Europe)` folders
4. For disk drive BIOS: Use files from `[BIOS] Commodore 1541` folders

### CCS64 (Commodore Computer 64)

CCS64 is another popular Commodore 64 emulator for Windows.

#### Loading Cartridge Files (.crt)
1. Open CCS64
2. Go to **Cartridge > Attach Cartridge**
3. Select the .crt file from this collection
4. The cartridge will be loaded automatically

#### Loading Disk Images (.d64)
1. Open CCS64
2. Go to **Disk Drive > Attach Disk Image**
3. Select the .d64 file from this collection
4. The disk will be mounted in drive 8
5. Use standard C64 commands to access the disk

## Complete File Catalog

### BIOS/Firmware Files

Commodore 64 system BIOS and disk drive firmware ROMs.

#### Commodore 64 System BIOS

| File Name | Size | Type | Description |
|-----------|------|------|-------------|
| 901225-01 (USA, Europe) (R1).u5 | 4KB | u5 | C64 Character ROM (Revision 1) |
| 901225-01 (USA, Europe) (R2).u5 | 4KB | u5 | C64 Character ROM (Revision 2) |
| 901225-01 (USA, Europe) (R3).u5 | 4KB | u5 | C64 Character ROM (Revision 3) |
| 901225-01 (USA, Europe).u5 | 4KB | u5 | C64 Character ROM (64C) |
| 901225-01 (USA, Europe).u5 | 4KB | u5 | C64 Character ROM (Educator 64) |
| 901225-01 (USA, Europe).u5 | 4KB | u5 | C64 Character ROM (SX-64) |
| 901226-01 (USA, Europe) (R1).u3 | 8KB | u3 | C64 BASIC ROM (Revision 1) |
| 901226-01 (USA, Europe) (R2).u3 | 8KB | u3 | C64 BASIC ROM (Revision 2) |
| 901226-01 (USA, Europe) (R3).u3 | 8KB | u3 | C64 BASIC ROM (Revision 3) |
| 901226-01 (USA, Europe).u3 | 8KB | u3 | C64 BASIC ROM (Educator 64) |
| 901226-01 (USA, Europe).u3 | 8KB | u3 | C64 BASIC ROM (SX-64) |
| 901227-01 (USA, Europe) (R1).u4 | 8KB | u4 | C64 KERNAL ROM (Revision 1) |
| 901227-02 (USA, Europe) (R2).u4 | 8KB | u4 | C64 KERNAL ROM (Revision 2) |
| 901227-03 (USA, Europe) (R3).u4 | 8KB | u4 | C64 KERNAL ROM (Revision 3) |
| 901246-01 (USA, Europe).u4 | 8KB | u4 | C64 KERNAL ROM (Educator 64) |
| 251104-04 (USA, Europe).u4 | 8KB | u4 | C64 KERNAL ROM (SX-64) |
| 251913-01 (USA, Europe).u4 | 16KB | u4 | C64C KERNAL ROM |

#### Commodore 1541 Disk Drive BIOS

| File Name | Size | Type | Description |
|-----------|------|------|-------------|
| 325302-01 (Japan, USA).ub3 | 8KB | ub3 | 1541 Drive ROM (Japan/USA) |
| 325302-01 (World).ub3 | 8KB | ub3 | 1541 Drive ROM (World) |
| 325302-01 (World) (R1).ub3 | 8KB | ub3 | 1541 Drive ROM (World R1) |
| 325302-01 (World) (R2).ub3 | 8KB | ub3 | 1541 Drive ROM (World R2) |
| 901229-01 (Japan, USA).ub4 | 8KB | ub4 | 1541 Drive ROM (Japan/USA) |
| 901229-02 (World).ub4 | 8KB | ub4 | 1541 Drive ROM (World) |
| 901229-03 (World) (R1).ub4 | 8KB | ub4 | 1541 Drive ROM (World R1) |
| 901229-05 (World) (R2).ub4 | 8KB | ub4 | 1541 Drive ROM (World R2) |

#### Additional ROM Chips

| File Name | Size | Type | Description |
|-----------|------|------|-------------|
| 251968-01 (World).ua2 | 16KB | ua2 | ROM Chip 251968-01 |
| 251968-02 (World) (R1).ua2 | 16KB | ua2 | ROM Chip 251968-02 (Revision 1) |
| 251968-03 (World).u4 | 16KB | u4 | ROM Chip 251968-03 |
| 310654-03 (World).u2 | 32KB | u2 | ROM Chip 310654-03 |
| 310654-05 (World) (R1).u2 | 32KB | u2 | ROM Chip 310654-05 (Revision 1) |
| 315090-01 (World).u2 | 32KB | u2 | ROM Chip 315090-01 |
| 318045-01 (World).u2 | 32KB | u2 | ROM Chip 318045-01 |
| 318045-02 (World) (R1).u2 | 32KB | u2 | ROM Chip 318045-02 (Revision 1) |
| 318047-01 (World).102 | 32KB | 102 | ROM Chip 318047-01 |

### Game Cartridges

#### 8KB Games

| File Name | Size | Type |
|-----------|------|------|
| 128er Quickload (USA, Europe) (Program).crt | 8KB | crt |
| 64 Doctor (USA, Europe) (Program).crt | 8KB | crt |
| 64MON (USA, Europe) (v1.03) (Program).crt | 8KB | crt |
| Alien Sidestep (USA, Europe).crt | 8KB | crt |
| Alpha Build (USA, Europe).crt | 8KB | crt |
| Astroblitz (USA, Europe).crt | 8KB | crt |
| Attack of the Mutant Camels (USA).crt | 8KB | crt |
| Avenger (USA, Europe) (v03) (MAX).crt | 8KB | crt |
| Bug Crusher (USA, Europe).crt | 8KB | crt |
| C-64 Diagnostic (USA, Europe) (Rev 586220) (Program).crt | 8KB | crt |
| C-64 Import Test Diag (USA, Europe) (Program).crt | 8KB | crt |
| Centipede (USA, Europe).crt | 8KB | crt |
| Close Encounters of the Worst Kind (USA, Europe).crt | 8KB | crt |
| Commodore 64 Diagnostic (USA, Europe) (Program).crt | 8KB | crt |
| Cosmic Life (USA, Europe).crt | 8KB | crt |
| Dance Fantasy (USA, Europe).crt | 8KB | crt |
| Dela S-4-Modul (USA, Europe) (Program).crt | 8KB | crt |
| Diary 64 (USA, Europe) (Program).crt | 8KB | crt |
| Doc'64 (USA, Europe) (v2.2) (Program).crt | 8KB | crt |
| Dot Gobbler (USA, Europe) (Alt 1).crt | 8KB | crt |
| Dot Gobbler (USA, Europe).crt | 8KB | crt |
| Electronic Mailbox-64 (USA, Europe) (Program).crt | 8KB | crt |
| Epyx Fast Load Cartridge (USA, Europe) (Program).crt | 8KB | crt |
| ExBASIC Level II (USA, Europe) (v64.1) (Program).crt | 8KB | crt |
| Facemaker (USA, Europe).crt | 8KB | crt |
| Falconian Invaders (USA, Europe).crt | 8KB | crt |
| Financial Advisor, The (USA, Europe) (Program).crt | 8KB | crt |
| Fraction Fever (USA, Europe).crt | 8KB | crt |
| Frog Master (USA, Europe).crt | 8KB | crt |
| Graf 64 (USA, Europe) (Program).crt | 8KB | crt |
| Gridrunner (USA, Europe).crt | 8KB | crt |
| Gridrunner II - Attack of the Mutant Camels (USA).crt | 8KB | crt |
| HES Mon 64 (USA, Europe) (Program).crt | 8KB | crt |
| HES Mon 64 (USA, Europe) (Proto) (Program).crt | 8KB | crt |
| HES Writer 64 (USA, Europe) (Program).crt | 8KB | crt |
| Hop Along Counting (USA, Europe).crt | 8KB | crt |
| Human Skeleton Tutorial (USA).crt | 8KB | crt |
| Jawbreaker (USA, Europe).crt | 8KB | crt |
| Jukebox (USA, Europe).crt | 8KB | crt |
| Jupiter Lander (World) (v02) (MAX).crt | 8KB | crt |
| Kickman (World) (v03) (MAX).crt | 8KB | crt |
| Kids on Keys (USA, Europe).crt | 8KB | crt |
| Kindercomp (USA, Europe).crt | 8KB | crt |
| Laser Cycles (USA, Europe).crt | 8KB | crt |
| Lazer Zone (USA, Europe).crt | 8KB | crt |
| LeMans (USA, Europe) (MAX).crt | 8KB | crt |
| Mario's Brewery (USA, Europe).crt | 8KB | crt |
| Maze Man (USA, Europe).crt | 8KB | crt |
| Memory Manor (USA, Europe).crt | 8KB | crt |
| Minnesota Fat's Pool Challenger (USA).crt | 8KB | crt |
| Moondust (USA, Europe).crt | 8KB | crt |
| Mr. Cool (USA, Europe).crt | 8KB | crt |
| Mr. TNT (USA, Europe).crt | 8KB | crt |
| Music Composer (World) (MAX).crt | 8KB | crt |
| Music Machine (USA, Europe) (MAX).crt | 8KB | crt |
| Number Nabber, Shape Grabber (USA, Europe).crt | 8KB | crt |
| Number Tumblers (USA, Europe).crt | 8KB | crt |
| Omega Race (USA, Europe).crt | 8KB | crt |
| Pac-Man (USA, Europe).crt | 8KB | crt |
| Pipes (USA, Europe).crt | 8KB | crt |
| Pit, The (USA, Europe).crt | 8KB | crt |
| Pitfall! (USA, Europe).crt | 8KB | crt |
| REX-Ramfloppy (USA, Europe) (v4.0) (Program).crt | 8KB | crt |
| Retro Ball (USA, Europe).crt | 8KB | crt |
| Save New York (USA, Europe).crt | 8KB | crt |
| Sea Speller (USA, Europe).crt | 8KB | crt |
| Sea Wolf (USA, Europe) (MAX).crt | 8KB | crt |
| Song Maker (USA, Europe).crt | 8KB | crt |
| Space Action (USA, Europe).crt | 8KB | crt |
| Space Ric-O-Shay (USA, Europe).crt | 8KB | crt |
| Speed Math & Bingo Math (USA, Europe) (v01) (MAX).crt | 8KB | crt |
| Speedsaver Combi (USA, Europe) (Program).crt | 8KB | crt |
| Spitball (USA, Europe).crt | 8KB | crt |
| Star Post (USA, Europe).crt | 8KB | crt |
| Stat 64 (USA, Europe) (Program).crt | 8KB | crt |
| States and Capitals Tutorial (USA).crt | 8KB | crt |
| Stix (USA, Europe).crt | 8KB | crt |
| Super Expander 64 (USA, Europe) (Program).crt | 8KB | crt |
| Super Sketch (USA, Europe).crt | 8KB | crt |
| Super Smash (USA, Europe).crt | 8KB | crt |
| Tank Wars (USA, Europe).crt | 8KB | crt |
| Tenpins (USA, Europe).crt | 8KB | crt |
| Threshold (USA, Europe).crt | 8KB | crt |
| Tool-64, The (USA, Europe).crt | 8KB | crt |
| Trashman (USA, Europe).crt | 8KB | crt |
| Turbo Maze Man (USA, Europe).crt | 8KB | crt |
| Tyler's Dungeons (USA, Europe).crt | 8KB | crt |
| Ultrex Quadro Maze (USA, Europe).crt | 8KB | crt |
| Up for Grabs (USA, Europe).crt | 8KB | crt |
| Utah Counties Tutorial (USA).crt | 8KB | crt |
| Visible Solar System, The (USA, Europe) (MAX).crt | 8KB | crt |

#### 16KB Games

| File Name | Size | Type |
|-----------|------|------|
| Activision Decathlon, The (USA, Europe).crt | 16KB | crt |
| Adventure 1 - The Mutant Spiders (USA, Europe).crt | 16KB | crt |
| Adventure 3 - The Fourth Sarcophagus (USA, Europe).crt | 16KB | crt |
| Adventure Creator (USA, Europe).crt | 16KB | crt |
| Aegean Voyage (USA, Europe).crt | 16KB | crt |
| Alf in the Color Caves (USA, Europe).crt | 16KB | crt |
| Alphabet Zoo (USA, Europe).crt | 16KB | crt |
| Arnie Armchair's Howzat Cricket Game (USA, Europe).crt | 16KB | crt |
| BC's Quest for Tires (USA, Europe).crt | 16KB | crt |
| Battlezone (USA, Europe).crt | 16KB | crt |
| Beamrider (USA, Europe).crt | 16KB | crt |
| Big Bird's Funhouse (USA, Europe).crt | 16KB | crt |
| Big Bird's Special Delivery (USA, Europe).crt | 16KB | crt |
| Black Box (USA, Europe) (v2.0) (Program).crt | 16KB | crt |
| Blueprint (USA, Europe).crt | 16KB | crt |
| Bridge 64 (USA, Europe).crt | 16KB | crt |
| Bubble Burst (USA, Europe).crt | 16KB | crt |
| Buck Rogers - Planet of Zoom (USA, Europe).crt | 16KB | crt |
| Castle Hassle (USA, Europe).crt | 16KB | crt |
| Checkers (USA, Europe).crt | 16KB | crt |
| Choplifter! (USA, Europe).crt | 16KB | crt |
| Coco-Notes featuring... the Jazz Scats! (USA, Europe).crt | 16KB | crt |
| Congo Bongo (USA, Europe).crt | 16KB | crt |
| Crisis Mountain (USA, Europe).crt | 16KB | crt |
| Crystal Castles (USA, Europe) (Proto).crt | 16KB | crt |
| Dancing Feats (USA, Europe).crt | 16KB | crt |
| Defender (USA, Europe).crt | 16KB | crt |
| Delta Drawing (USA, Europe) (Program).crt | 16KB | crt |
| Designer's Pencil, The (USA, Europe) (Program).crt | 16KB | crt |
| Diamond Mine (USA, Europe).crt | 16KB | crt |
| Dig Dug (USA, Europe).crt | 16KB | crt |
| Donkey Kong (USA, Europe).crt | 16KB | crt |
| Dragonsden (USA, Europe).crt | 16KB | crt |
| Ducks Ahoy! (USA, Europe).crt | 16KB | crt |
| Ernie's Magic Shapes (USA, Europe).crt | 16KB | crt |
| Espial (USA, Europe).crt | 16KB | crt |
| Final Cartridge, The (USA, Europe) (Program).crt | 16KB | crt |
| Frogger (USA, Europe).crt | 16KB | crt |
| Frogger II - Threeedeep! (USA, Europe).crt | 16KB | crt |
| Galaxian (USA, Europe).crt | 16KB | crt |
| Galaxions + Munchman (USA, Europe).crt | 16KB | crt |
| Gateway to Apshai (USA, Europe).crt | 16KB | crt |
| Gorf (USA, Europe).crt | 16KB | crt |
| Gyruss (USA, Europe).crt | 16KB | crt |
| H.E.R.O. - Helicopter Emergency Rescue Operation (USA, Europe).crt | 16KB | crt |
| Halftime Battlin' Bands featuring... the Jazz Scats! (USA, Europe).crt | 16KB | crt |
| International Football (USA, Europe).crt | 16KB | crt |
| Jack Attack (USA, Europe).crt | 16KB | crt |
| James Bond 007 (USA, Europe).crt | 16KB | crt |
| Juice! (USA, Europe).crt | 16KB | crt |
| Jumpman Junior (USA, Europe).crt | 16KB | crt |
| Jungle Hunt (USA, Europe).crt | 16KB | crt |
| Lazarian (USA, Europe).crt | 16KB | crt |
| Learning with Leeper (USA, Europe).crt | 16KB | crt |
| Linking Logic (USA, Europe).crt | 16KB | crt |
| Lode Runner (USA, Europe).crt | 16KB | crt |
| Logic Levels (USA, Europe).crt | 16KB | crt |
| Lunar Leeper (USA, Europe).crt | 16KB | crt |
| MasterType (USA, Europe).crt | 16KB | crt |
| Math Mileage (USA, Europe).crt | 16KB | crt |
| Maze Master (USA, Europe).crt | 16KB | crt |
| Miner 2049er Starring Bounty Bob (USA, Europe).crt | 16KB | crt |
| Moon Patrol (USA, Europe).crt | 16KB | crt |
| Motor Mania (USA, Europe).crt | 16KB | crt |
| Mountain King (USA, Europe).crt | 16KB | crt |
| Movie Musical Madness Starring the Jazz Scats (USA, Europe).crt | 16KB | crt |
| Ms. Pac-Man (USA, Europe).crt | 16KB | crt |
| Nova Blast (USA, Europe).crt | 16KB | crt |
| Oil's Well (USA, Europe).crt | 16KB | crt |
| Paint Brush (USA, Europe).crt | 16KB | crt |
| Pastfinder (USA, Europe).crt | 16KB | crt |
| Peanut Butter Panic (USA, Europe).crt | 16KB | crt |
| Pitfall II - Lost Caverns (USA, Europe).crt | 16KB | crt |
| Pitstop (USA, Europe).crt | 16KB | crt |
| Pole Position (USA, Europe).crt | 16KB | crt |
| Popeye (USA, Europe).crt | 16KB | crt |
| Princess and the Frog (USA, Europe).crt | 16KB | crt |
| Q-bert (USA, Europe).crt | 16KB | crt |
| Rack 'em Up! (USA, Europe).crt | 16KB | crt |
| Ranch (USA, Europe).crt | 16KB | crt |
| River Raid (USA, Europe).crt | 16KB | crt |
| Robotron - 2084 (USA, Europe).crt | 16KB | crt |
| Rootin' Tootin' (USA, Europe).crt | 16KB | crt |
| Sales Cartridge (USA, Europe).crt | 16KB | crt |
| Sammy Lightfoot (USA, Europe).crt | 16KB | crt |
| Seafox (USA, Europe).crt | 16KB | crt |
| Seahorse Hide'n Seek (USA, Europe).crt | 16KB | crt |
| Serpentine (USA, Europe).crt | 16KB | crt |
| Sesame Street - Letter-Go-Round (USA, Europe).crt | 16KB | crt |
| Solar Fox (USA, Europe).crt | 16KB | crt |
| Space Shuttle - A Journey into Space (USA, Europe).crt | 16KB | crt |
| Spy Hunter (USA, Europe).crt | 16KB | crt |
| Star Ranger (USA, Europe).crt | 16KB | crt |
| Star Trek - Strategic Operations Simulator (USA, Europe).crt | 16KB | crt |
| Star Wars - The Arcade Game (USA, Europe).crt | 16KB | crt |
| Story Machine (USA, Europe).crt | 16KB | crt |
| Tapper (USA, Europe).crt | 16KB | crt |
| Timebound (USA, Europe).crt | 16KB | crt |
| Tooth Invaders (USA, Europe).crt | 16KB | crt |
| Toy Bizarre (USA, Europe).crt | 16KB | crt |
| Up & Add'Em (USA, Europe).crt | 16KB | crt |
| Up'n Down (USA, Europe).crt | 16KB | crt |
| Viduzzles - Computerized Jigsaw Puzzles (USA, Europe).crt | 16KB | crt |
| Viking Raider (USA, Europe)/Viking Raider (USA, Europe).crt | 16KB | crt |
| Warp Speed (USA, Europe) (v1) (Program).crt | 16KB | crt |
| Warp Speed (USA, Europe) (v2.0) (Program).crt | 16KB | crt |
| Webster - The Word Game (USA, Europe).crt | 16KB | crt |
| Wizard of Id's Wiztype, The (USA, Europe).crt | 16KB | crt |
| Wizard of Wor (USA, Europe).crt | 16KB | crt |
| Write Now! 64 (USA, Europe) (Program).crt | 16KB | crt |
| Zenji (USA, Europe).crt | 16KB | crt |
| Zone Ranger (USA, Europe).crt | 16KB | crt |
| Pinball Spectacular (World) (MAX).crt | 16KB | crt |
| Power Cartridge (USA, Europe) (Program).crt | 16KB | crt |
| Simons' BASIC (USA, Europe) (Program).crt | 16KB | crt |

#### 20KB Games

| File Name | Size | Type |
|-----------|------|------|
| Super Zaxxon (USA, Europe).crt | 20KB | crt |
| Zaxxon (USA, Europe).crt | 20KB | crt |

#### 32KB Games

| File Name | Size | Type |
|-----------|------|------|
| Action Replay Professional (USA) (v5.0) (Program).crt | 32KB | crt |
| Ghostbusters (USA, Europe).crt | 32KB | crt |
| Kung-Fu Master (USA, Europe).crt | 32KB | crt |
| Leader Board - Pro Golf Simulator (USA, Europe).crt | 32KB | crt |
| Magic Desk I - Type and File (USA, Europe) (CCS) (Program).crt | 32KB | crt |
| Magic Desk I - Type and File (USA, Europe) (VICE) (Program).crt | 32KB | crt |
| Nordic Power Action Cartridge (USA, Europe) (v7.2) (Program).crt | 32KB | crt |
| Park Patrol (USA, Europe).crt | 32KB | crt |
| Tennis (USA) (CCS).crt | 32KB | crt |
| Tennis (USA) (VICE).crt | 32KB | crt |
| Tenpins + Meteor Runner + Vortex (USA, Europe) (Megafun).crt | 32KB | crt |

#### 64KB Games

| File Name | Size | Type |
|-----------|------|------|
| COMAL 80 (USA, Europe) (Program)/COMAL 80 (USA, Europe) (Program).crt | 64KB | crt |
| Colossus Chess + Silicon Syborgs + International Football (USA, Europe) (Super Games).crt | 64KB | crt |
| Final Cartridge III, The (USA, Europe) (Dec 88) (Program).crt | 64KB | crt |
| Final Cartridge III, The (USA, Europe) (May 88) (Program).crt | 64KB | crt |
| Final Cartridge III, The (USA, Europe) (Nov 87) (Program).crt | 64KB | crt |
| Final Cartridge III, The (USA, Europe) (Sep 87) (Program).crt | 64KB | crt |
| Super Snapshot 5 (USA) (Program).crt | 64KB | crt |
| BadLands (USA, Europe).crt | 64KB | crt |
| Frogger + River Raid + Activision Decathlon, The + Beamrider (USA, Europe) (Arcade Classic Pak).crt | 64KB | crt |
| Magic Formel (USA, Europe) (v1.2) (Program).crt | 64KB | crt |
| Vindicators (USA, Europe).crt | 64KB | crt |
| Wonder Boy (USA, Europe).crt | 64KB | crt |

#### 128KB Games

| File Name | Size | Type |
|-----------|------|------|
| After the War (USA, Europe).crt | 128KB | crt |
| Cyberball (USA, Europe).crt | 128KB | crt |
| Double Dragon (USA, Europe) (HES).crt | 128KB | crt |
| Double Dragon (USA, Europe) (Ocean).crt | 128KB | crt |
| Narco Police (USA, Europe).crt | 128KB | crt |
| Professional Skateboard Simulator + Fast Food + Pro Tennis Simulator (USA, Europe) (Fun Play).crt | 128KB | crt |
| Satan (USA, Europe).crt | 128KB | crt |

#### 512KB Games

| File Name | Size | Type |
|-----------|------|------|
| Ninja Remix (USA, Europe).crt | 512KB | crt |

### Utility Cartridges

#### Diagnostic Tools

| File Name | Size | Type |
|-----------|------|------|
| 128er Quickload (USA, Europe) (Program).crt | 8KB | crt |
| 64 Doctor (USA, Europe) (Program).crt | 8KB | crt |
| 64MON (USA, Europe) (v1.03) (Program).crt | 8KB | crt |
| C-64 Diagnostic (USA, Europe) (Rev 586220) (Program).crt | 8KB | crt |
| C-64 Import Test Diag (USA, Europe) (Program).crt | 8KB | crt |
| Commodore 64 Diagnostic (USA, Europe) (Program).crt | 8KB | crt |

#### Fast Load Cartridges

| File Name | Size | Type |
|-----------|------|------|
| Epyx Fast Load Cartridge (USA, Europe) (Program).crt | 8KB | crt |
| Final Cartridge, The (USA, Europe) (Program).crt | 16KB | crt |
| Final Cartridge III, The (USA, Europe) (Dec 88) (Program).crt | 64KB | crt |
| Final Cartridge III, The (USA, Europe) (May 88) (Program).crt | 64KB | crt |
| Final Cartridge III, The (USA, Europe) (Nov 87) (Program).crt | 64KB | crt |
| Final Cartridge III, The (USA, Europe) (Sep 87) (Program).crt | 64KB | crt |
| Nordic Power Action Cartridge (USA, Europe) (v7.2) (Program).crt | 32KB | crt |
| Super Snapshot 5 (USA) (Program).crt | 64KB | crt |
| Speedsaver $C000 (USA, Europe) (Program).crt | 4KB | crt |
| Speedsaver Combi (USA, Europe) (Program).crt | 8KB | crt |

#### Monitor/Debug Cartridges

| File Name | Size | Type |
|-----------|------|------|
| 64MON (USA, Europe) (v1.03) (Program).crt | 8KB | crt |
| Action Replay Professional (USA) (v5.0) (Program).crt | 32KB | crt |
| HES Mon 64 (USA, Europe) (Program).crt | 8KB | crt |
| HES Mon 64 (USA, Europe) (Proto) (Program).crt | 8KB | crt |

#### Utility Programs

| File Name | Size | Type |
|-----------|------|------|
| Black Box (USA, Europe) (v2.0) (Program).crt | 16KB | crt |
| Dela S-4-Modul (USA, Europe) (Program).crt | 8KB | crt |
| Diary 64 (USA, Europe) (Program).crt | 8KB | crt |
| Doc'64 (USA, Europe) (v2.2) (Program).crt | 8KB | crt |
| Electronic Mailbox-64 (USA, Europe) (Program).crt | 8KB | crt |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program).crt | 8KB | crt |
| Financial Advisor, The (USA, Europe) (Program).crt | 8KB | crt |
| Graf 64 (USA, Europe) (Program).crt | 8KB | crt |
| HES Writer 64 (USA, Europe) (Program).crt | 8KB | crt |
| Magic Desk I - Type and File (USA, Europe) (CCS) (Program).crt | 32KB | crt |
| Magic Desk I - Type and File (USA, Europe) (VICE) (Program).crt | 32KB | crt |
| Power Cartridge (USA, Europe) (Program).crt | 16KB | crt |
| REX-Ramfloppy (USA, Europe) (v4.0) (Program).crt | 8KB | crt |
| Stat 64 (USA, Europe) (Program).crt | 8KB | crt |
| Super Expander 64 (USA, Europe) (Program).crt | 8KB | crt |
| Tool-64, The (USA, Europe).crt | 8KB | crt |
| Warp Speed (USA, Europe) (v1) (Program).crt | 16KB | crt |
| Warp Speed (USA, Europe) (v2.0) (Program).crt | 16KB | crt |
| Write Now! 64 (USA, Europe) (Program).crt | 16KB | crt |

### Programming Languages

| File Name | Size | Type |
|-----------|------|------|
| C64-FORTH (USA, Europe) (Program).crt | 12KB | crt |
| COMAL 80 (USA, Europe) (Program)/COMAL 80 (USA, Europe) (Program).crt | 64KB | crt |
| COMAL 80 (USA, Europe) (Program)/COMAL 80 (USA, Europe) (Program).d64 | 170KB | d64 |
| ExBASIC Level II (USA, Europe) (v64.1) (Program).crt | 8KB | crt |
| Simons' BASIC (USA, Europe) (Program).crt | 16KB | crt |
| Super Expander 64 (USA, Europe) (Program).crt | 8KB | crt |

### Productivity Software

#### Spreadsheets

| File Name | Size | Type |
|-----------|------|------|
| Calc Result - The Spread Sheet - Advanced (USA, Europe) (Program)/Calc Result - The Spread Sheet - Advanced (USA, Europe) (Program).crt | 8KB | crt |
| Calc Result - The Spread Sheet - Advanced (USA, Europe) (Program)/Calc Result - The Spread Sheet - Advanced (USA, Europe) (Program).d64 | 170KB | d64 |
| Calc Result - The Spread Sheet - Easy (USA, Europe) (Alt 1) (Program)/Calc Result - The Spread Sheet - Easy (USA, Europe) (Alt 1) (Program) (hn61364).bin | 8KB | bin |
| Calc Result - The Spread Sheet - Easy (USA, Europe) (Alt 1) (Program)/Calc Result - The Spread Sheet - Easy (USA, Europe) (Alt 1) (Program) (hn613128).bin | 16KB | bin |
| Calc Result - The Spread Sheet - Easy (USA, Europe) (Alt 1) (Program)/Calc Result - The Spread Sheet - Easy (USA, Europe) (Alt 1) (Program) (ECRBLK).bin | 8KB | bin |
| Calc Result - The Spread Sheet - Easy (USA, Europe) (Alt 1) (Program)/Calc Result - The Spread Sheet - Easy (USA, Europe) (Alt 1) (Program) (ECRBLU).bin | 8KB | bin |
| Calc Result - The Spread Sheet - Easy (USA, Europe) (Alt 1) (Program)/Calc Result - The Spread Sheet - Easy (USA, Europe) (Alt 1) (Program) (ECRGRN).bin | 8KB | bin |
| Calc Result - The Spread Sheet - Easy (USA, Europe) (Program)/Calc Result - The Spread Sheet - Easy (USA, Europe) (Program).crt | 8KB | crt |

#### Word Processors

| File Name | Size | Type |
|-----------|------|------|
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program).crt | 8KB | crt |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Expert).t64 | 89KB | t64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Euc29).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Ex32).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Ex32u).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Expert21).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Expert27).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Expert29).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Expert32).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Utility).d64 | 170KB | d64 |
| Write Now! 64 (USA, Europe) (Program).crt | 16KB | crt |

#### Graphics/Drawing

| File Name | Size | Type |
|-----------|------|------|
| Delta Drawing (USA, Europe) (Program).crt | 16KB | crt |
| Designer's Pencil, The (USA, Europe) (Program).crt | 16KB | crt |
| Paint Brush (USA, Europe).crt | 16KB | crt |
| Super Sketch (USA, Europe).crt | 8KB | crt |

#### Other Productivity

| File Name | Size | Type |
|-----------|------|------|
| Magic Formel (USA, Europe) (v1.2) (Program).crt | 64KB | crt |
| Magic Voice (USA, Europe) (Program).bin | 16KB | bin |

### Educational Software

| File Name | Size | Type |
|-----------|------|------|
| Alphabet Zoo (USA, Europe).crt | 16KB | crt |
| Big Bird's Funhouse (USA, Europe).crt | 16KB | crt |
| Big Bird's Special Delivery (USA, Europe).crt | 16KB | crt |
| Ernie's Magic Shapes (USA, Europe).crt | 16KB | crt |
| Fraction Fever (USA, Europe).crt | 8KB | crt |
| Hop Along Counting (USA, Europe).crt | 8KB | crt |
| Human Skeleton Tutorial (USA).crt | 8KB | crt |
| Kids on Keys (USA, Europe).crt | 8KB | crt |
| Kindercomp (USA, Europe).crt | 8KB | crt |
| Learning with Leeper (USA, Europe).crt | 16KB | crt |
| Math Mileage (USA, Europe).crt | 16KB | crt |
| Number Nabber, Shape Grabber (USA, Europe).crt | 8KB | crt |
| Number Tumblers (USA, Europe).crt | 8KB | crt |
| Sea Speller (USA, Europe).crt | 8KB | crt |
| Sesame Street - Letter-Go-Round (USA, Europe).crt | 16KB | crt |
| States and Capitals Tutorial (USA).crt | 8KB | crt |
| Tooth Invaders (USA, Europe).crt | 16KB | crt |
| Utah Counties Tutorial (USA).crt | 8KB | crt |
| Visible Solar System, The (USA, Europe) (MAX).crt | 8KB | crt |

### Multi-Game Cartridges

| File Name | Size | Type | Games Included |
|-----------|------|------|----------------|
| Colossus Chess + Silicon Syborgs + International Football (USA, Europe) (Super Games).crt | 64KB | crt | 3 games |
| Frogger + River Raid + Activision Decathlon, The + Beamrider (USA, Europe) (Arcade Classic Pak).crt | 64KB | crt | 4 games |
| Professional Skateboard Simulator + Fast Food + Pro Tennis Simulator (USA, Europe) (Fun Play).crt | 128KB | crt | 3 games |
| Tenpins + Meteor Runner + Vortex (USA, Europe) (Megafun).crt | 32KB | crt | 3 games |

### Binary Files

| File Name | Size | Type |
|-----------|------|------|
| IEEE-488 (USA, Europe) (Program).bin | 4KB | bin |
| Capture 2 (USA, Europe) (Program).bin | 8KB | bin |
| Express Cartridge (USA, Europe) (Program).bin | 32KB | bin |
| Magic Voice (USA, Europe) (Program).bin | 16KB | bin |
| Super Explode 5 (USA, Europe) (Program).bin | 16KB | bin |
| Videomate (USA, Europe) (Program).bin | 16KB | bin |

### Disk Images

| File Name | Size | Type |
|-----------|------|------|
| COMAL 80 (USA, Europe) (Program)/COMAL 80 (USA, Europe) (Program).d64 | 170KB | d64 |
| Calc Result - The Spread Sheet - Advanced (USA, Europe) (Program)/Calc Result - The Spread Sheet - Advanced (USA, Europe) (Program).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Euc29).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Ex32).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Ex32u).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Expert21).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Expert27).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Expert29).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Expert32).d64 | 170KB | d64 |
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Utility).d64 | 170KB | d64 |
| Viking Raider (USA, Europe)/Viking Raider (USA, Europe).d64 | 170KB | d64 |

### Tape Images

| File Name | Size | Type |
|-----------|------|------|
| Expert, The (USA, Europe) (Program)/Expert, The (USA, Europe) (Program) (Expert).t64 | 89KB | t64 |

## Summary Statistics

- **Total Files**: 300
- **BIOS/Firmware**: 27 files
- **Game Cartridges**: ~150 files
- **Utility Cartridges**: ~30 files
- **Programming Languages**: 6 files
- **Productivity Software**: ~20 files
- **Educational Software**: 18 files
- **Multi-Game Cartridges**: 4 files
- **Binary Files**: 6 files
- **Disk Images**: 11 files
- **Tape Images**: 1 file

## Notes

- All files are from USA, Europe, or World (Japan) regions
- File sizes include cartridge headers where applicable
- Some cartridges have multiple versions (e.g., Final Cartridge III has 4 versions)
- BIOS files are organized by hardware revision
- Disk images (.d64) contain complete disk contents with directory structure
- This collection is intended for use with Commodore 64 emulators only
