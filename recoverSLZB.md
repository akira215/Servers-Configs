# Use app_clear Firmware (for Severe Corruption)

Use the `app_clear` firmware to completely erase all content after the bootloader (including NVM3 and IEEE address token):

1. Stop `zigbee2mqtt`service

2. Download [EFR32MG21A020F768IM32_app_clear_0_786432_8192_16384.gbl](https://github.com/Nerivec/silabs-firmware-recovery/blob/main/gbl-builds/EFR32MG21A020F768IM32_app_clear_0_786432_8192_16384.gbl) (SLZB-06M chip is EFR32MG21A020F768IM32) or the one corresponding to the radio chip [silabs-firmware-recovery/gbl-builds/](https://github.com/Nerivec/silabs-firmware-recovery/tree/main/gbl-builds)

3. In SLZB Web UI Settings and **Tools → Firmware update → Flash custom firmware**, upload this file

4. After flashing, the radio module will "appear dead", this is normal, do not unplug power

5. Reboot SLZB

6. Then flash the normal coordinator firmware through Radio module OTA update (such as Stable 20250220)

7. Reboot SLZB again

8. Flash custom IEEE address **Z2M and ZHA → Flash custom IEEE address** and then **Write IEEE address**

9. Restart `zigbee2mqtt`service

**Important:** After app_clear, the IEEE address will be regenerated as the factory default. Do not write back the old IEEE address, the new address is part of the fix.
