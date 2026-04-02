# MH Oldschool server setup
This guide compiles all guides required to play on the MH Oldschool community servers for Monster Hunter 1, Monster Hunter G and Monster Hunter Dos. <br>
Unless stated, all information can be used for any of the 3 games. <br>
Instructions for both emulators and real hardware is included.<br> <br>
## English patching
All servers require the use of the Japanese versions of the games. <br>
1. Aquire an ISO for the Japanese version of the game through legal means.
2. Download the English patch for your game.
    * [MH1](https://mholdschool.com/viewtopic.php?t=122)
    * [MHG](https://mholdschool.com/viewtopic.php?p=2533#p2533)
    * [MH2](https://mholdschool.com/viewtopic.php?t=89)
3. Extract each folder, open the english patch folder and open xdeltaUI.exe
4. Under Patch, choose "Open" and select the '.xdelta' file
5. Under Source File, choose "Open" and choose your .iso
6. Select where to save your ISO

## Real hardware use
If you would like to play the games on a real PS2, you will need to either boot from hard-drive on a modded PS2, or burn a disc. <br>
This section will instruct how to burn a DVD for use on an un-modded PS2 Slim (Only works for Slim PS2's)
### Required materials
* DVD Burner
* DVD-R
* [WinDIP](https://www.ps2-home.com/forum/viewtopic.php?t=1382) disk ID image patcher
* [FreeDVDBoot](https://www.ps2-home.com/forum/viewtopic.php?f=123&t=9778) ESR Patcher GUI
1. Run WinDIP
    1. Select the disk image file
    2. Press 'Scan' and wait for that to complete.
    3. Press 'Verify' and wait.
    4. Replace the X's in these codes with a digit 0-9 or letter A-F (any combination should be fine):
       * MH1 NTSC-J Disc ID: XX XX 01 70 F9 or XX XX 00 70 F9
       * MHG NTSC-J Disc ID: XX XX 01 70 F9 or XX XX 00 70 F9
       * MH2  NTSC-J Disc ID: XX XX 00 10 44
    5. Press 'Patch' and wait.
2. Run FreeDVDBoot ESR Patcher.
    1. Select the disk image after patching by WinDIP.
    2. Select the payload in the patcher's '/stuff/payloads/' directory (at time of writing, there's only one payload: '3.10_3.11_Hybrid')
    3. Press 'Patch' and wait
    4. Burn you patched ISO to a DVD
3. Boot the game.

## Connecting to the MH Oldschool Server
### If using an emulator 
[PCSX2](https://pcsx2.net/)
1. Go to Settings and select the "Network & HDD" option.
2. On Ethernet, check the box "Enabled" then switch the "Ethernet Device type" to "Sockets" and "Ethernet Device" to "Auto" (If its not set to that by default.)
3. On "DNS1 Address" and "DNS2 Address" switch to "Manual" and add the following address: 34.75.107.68

### Real Hardware/Continued Emulator setup
Entering the Network Settings menu
### Monster Hunter 1
1. On the Game Menu screen, select "Continue," and then select your hunter.
2. On the Mode Select screen, select "Town," the top option.
3. You will be met with a screen telling you not to remove your memory card. Press the circle button to continue.
4. Load or create a NET file.
5. You will be met with various screens. Press the circle button to advance through all of them until you see a menu.
6. On the "Network/Online" menu, select "Network Connection," the topmost option. On the following screen, select "Next," the top option.
7. You will be met with a list of all the Network Configurations you have saved, which is likely none. Select the topmost option, "Edit Network Configuration."
8. The game will ask you if you're sure that you want to continue. Select "Yes," the top option.

### Monster Hunter G
1. On the Game Menu screen, select "Network Options," on the bottom.
2. On the Network Options screen, select "Network Settings," second from the bottom.
3. You will be met with a disclaimer. Select "yes," the top option.
4. If prompted, create a NET file.

### Monster Hunter Dos
NOTE: Limited when playing on disc, often disconnects when playing with a full party.
1. On the Game Menu screen, select "Network Options," the second from the bottom.
2. On the Network Options screen, select "Add/Edit Connection Setting," above the green "Reset to Defaults" option.
3. You will be met with a disclaimer. Select "yes," the leftmost option.
4. If prompted, create a NET file.

### Changing DNS
1. On the Network Settings screen, select "Add Setting," the top option.
2. On the Save Location screen, select your preferred Memory Card to save the configuration to.
3. You are now editing your network settings. Press right to continue.
4. It will ask you for your hardware. Select the hardware you're using to connect to the internet (it is likely the only option). Press right to continue.
5. You will be met with a box telling you that you are now editing ISP settings. Select "OK."
6. It is now asking if you need an ID and password to connect to the internet. Select "Not Required." Press right to continue.
7. It is now asking if you want to change your IP address. Select "Auto." Press right to continue.
8. Real PS2:
   * It is asking if you want to change the DNS. Select "Manual." Press right to continue.
   * Change the Primary DNS to 34.75.107.68. You can leave Secondary DNS blank. Press right to continue.
Emulator:
   * It is now asking if you want to change the DNS. Select "Auto." Press right to continue.
9. If you want to, change the name of the ISP settings. Press right to continue.
10. Press the circle or cross button to save your settings.
11. It will ask you if you want to test the connection, if so, select "Yes," the leftmost option. If not, select the right option.
12. If you are testing the connection, press either circle or cross to begin the test, and wait for a while until it finishes.
13. You will be returned to the main Network Settings menu. Press the cancel button in order to return to the game.
14. Connect to the server

## Error -611
1. Download [MHOSDNS](https://github.com/MH-Oldschool/mhosdns/releases/tag/v0.1)
2. Unzip the file.
3. Open 'MHOSDNS.exe'
4. Select "Start Server"
5. Change the 34.75.107.68 that was previously enterd to the Loacl IP the program gives you

### Resources Used
* [Connection](https://mholdschool.com/viewtopic.php?t=120)
* [Emulator Setup](https://mholdschool.com/viewtopic.php?p=1968#p1968)
* [Burning Disc](https://pastebin.com/YX3J3WDm)
* [MHOSDNS](https://github.com/MH-Oldschool/mhosdns/releases/tag/v0.1)

DISCLAIMER: I did not create any of these guides, I only compiled them into a single guide as I found it a bit annoying having 5 seperate guides to get everything setup.<br>
If any of the original authors would like parts removed, please message '@en8r' in the MH Oldschool Discord server.<br>
If anybody finds any errors in this guide, please message '@en8r' in the MH Oldschool Discord Server.
