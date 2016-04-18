If you are booting AuReiNand for the first time, you will be greeted with the configuration menu.  
If you want to open the configuration menu again, simply hold the **SELECT** button 

![Config menu](https://vgy.me/6sShWs.png)

## Options:

- **Screen-init brightness**: Only useful if you have a **no-screen-init fork of A9LH** (like my own). Changes the brightness to be used by ARN's screen-init. It has no effect if your A9LH already has screen-init like dark-samus' fork.

---

- **New 3DS CPU**: Only useful for **New 3DS** consoles. This allows you to configure the processor the same way NTR CFW does:
 - **Off** disables the patch,
 - **Clock** enables New 3DS clock speed for all games
 - **L2** adds extra cache to the CPU _(Don't use this if your device crashes)_
 - **Clock+L2** enables the N3DS clock speed and adds extra cache to the CPU. _(Pick **Clock** if your device crashes)_

---

- **Force A9LH detection**: If, for some reason, you want to use the non-A9LH version of the CFW (the .dat + .3dsx) **after booting** a **9.0 Emu/SysNAND** on **arm9loaderhax**, you can force the same behavior you would get by booting with the **arm9loaderhax.bin** with this setting. Otherwise, this has no effect.

---

- **Autoboot SysNAND**: Determines if you want to boot **SysNAND** or **EmuNAND** by when **holding no buttons** on AuReiNand boot). 
 - If the option is **on**, **holding L** boots **the default EmuNAND**.
 - If the option is **off**, **holding L** boots **SysNAND**.

---

- **Use SysNAND FIRM as default (A9LH-only)**: This option does two things.  
 - **On**: 
    * Use **FIRM from SysNAND** to boot EmuNAND **with R** (You can't boot 10.x with 9.x NATIVE_FIRM).
    * aurei/firmware.bin will be used as a replacement for the **SysNAND FIRM**.
 - **Off**: 
    * Use **FIRM from EmuNAND** to boot SysNAND **with R** (You can't boot 10.x with 9.x NATIVE_FIRM).
    * aurei/firmware.bin will be used as a replacement for the **EmuNAND FIRM**.

---

- **Use second EmuNAND as default**: Makes the **second EmuNAND** the default. **This has no effect if there's no second EmuNAND.**
 - If the option is **on**, holding down **B** will boot the first EmuNAND.
 - If the options is **off**, holding down **B** will boot the second EmuNAND.

---

- **Enable region/language emulation**: Enables the region/language emulation feature. This allows some games which need a specific language to be set to work, and **DLCs for foreign games** to load. 
 - To use it:
    - Create a folder named **locales** inside aurei/
    - Create a .txt file with game's **title id** as the name (look them up on **www.3dsdb.com**). 
    - Inside the file,
         - Put **3 characaters for the region** ("JPN", "USA", "EUR", "AUS", "CHN", "KOR", "TWN")
         - Put **an empty space**
         - Put **2 characters for the language** ("JP", "EN", "FR", "DE", "IT", "ES", "ZH", "KO", "NL", "PT", "RU", "TW"). 
 - For example, to play Pokémon™ Y in Japanese language and region: 
    - Create `0004000000055E00.txt`
    - Put in `JPN JP`
    - Save

---

- **Use developer UNITINFO**: This makes the console be reported as an official development unit to the OS and applications. This makes debug options appear in the "An error has occurred" screen, and also allows you to run certain developer-unit system software on a retail console.
**This will block eShop from launching!**

---

- **Show current NAND in System Settings**: This displays the current NAND/FIRM instead of "Ver." in System Settings. 
 - The strings that can be shown are: 
    - **Emu** (**first EmuNAND** booted with its own FIRM), 
    - **EmuS** (**first EmuNAND** booted with **the SysNAND FIRM**), 
    - **Emu2** (**second EmuNAND** booted with its own FIRM), 
    - **Sys** (**SysNAND** booted with with its own FIRM), 
    - **SysE** (**SysNAND** booted with the first EmuNAND's FIRM).

---

- **Show GBA boot screen in patched AGB_FIRM**: Shows the original GBA boot animation when you launch a GBA game.

---

- **Enable splash screen with no screen-init**: Allows a **splash screen** (refer to the [Other features and notes](https://github.com/AuroraWright/AuReiNand/wiki/Other-features-and-notes) page) to be displayed if you have a fork of A9LH with no screen init. Leaving it off makes the boot completely silent and look like it's stock (unhacked).