macOS Ventura EFI for the Acer Aspire E5-523 using OpenCore. I will try to keep this EFI up to date with the latest OpenCore and kexts

<img width="1366" height="768" alt="Screenshot 2026-12-17 at 12 05 27 AM" src="https://github.com/user-attachments/assets/d8b7ccd2-098a-4587-8007-c8a8046b69e8" />

# WARNING! SMBIOS DETAILS ARE NOT INCLUDED IN THE CONFIG.PLIST.
You will have to use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate an **MacBookPro14,1** SMBIOS for your system, and add them to the config.plist.

Make sure you're on BIOS 1.18 before continuing. You can get it from Acer's website. Older versions may cause issues.

## Other macOS versions?
No. Ventura is the latest supported by MacBookPro14,1, so it's all I'll ever support. If you want a different version, feel free to fork this repo to modify it for whatever version you want. Do note newer versions will likely require OCLP.

## System specs
Do note if your hardware differs, while unlikely, you may have issues.
- CPU: AMD E2-9010
- GPU: AMD Radeon R2
- Audio: Realtek ALC255
- Wi-Fi: Atheros QCA9377
- Ethernet: Realtek RTL8411B
- Disk: Toshiba 500GB 5400RPM 2.5" HDD

## Issues
- macOS hangs when booting (usually after a line about USBToolBox), disconnect and reconnect all USB devices and it should continue booting. If you don't have any USB devices connected, connect one, then disconnect it when it continues booting.
- Audio does not work. AppleALC does not support our Bulldozer based APU and VoodooHDA won't load.
- Wi-Fi doesn't work. While there are multiple kexts aiming to support the QCA9377, none of them work. I recommend replacing with an Intel card.
- CPU and GPU temps don't read, as existing kexts don't support our Bulldozer based APU.
- In general, this is very slow and more a proof of concept. The 5400RPM HDD is basically unusable for modern macOS versions, and even when replaced with an SSD, the E2-9010 is a single core chip, and is extremely slow, and basically unusable for any sort of use.

If you notice any other problems, please open an issue (or pull request if you have a fix)

### BIOS settings
If you do not set these BIOS settings, macOS will **not** boot.

- Main -> Touchpad -> Basic (Advanced doesn't work in macOS)
- Boot -> Boot Mode -> UEFI
- Boot -> Secure Boot -> Disabled (if the option is greyed out, temporarily set a supervisor password, afterwards it’ll let you disable it, and you can remove the password afterwards.)
