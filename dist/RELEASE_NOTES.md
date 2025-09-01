# Release v31.07.25-stable-dirty

## Upgrading
* You can upload any of these release zip files from Duet Web Control (DWC), via the "Files -> System" link in the menu. This will overwrite any changes you have made to the SD card outside of the user-config.g file, so please ensure you have a backup of any custom files you want to keep.
* **NOTE**: If you upload the file via DWC and click 'Yes' to upgrade, the WiFi module will be flashed twice. There is currently no way around this, we need to do this to support extracting the file directly to the SD card for initial installations.
* The first time your machine reboots after installing the new release, it will switch back into Access Point mode and will _not_ connect to your WiFi network if it was configured to do so - this is because WiFi network details might be wiped when the WiFi module is updated, and bringing the board back up in AP mode allows recovery without having to connect over USB.
* You can connect to the access point using the password in the [documentation](https://millenniummachines.github.io/docs/milo/manual/chapters/90_install_rrf/#accessing-duet-web-control), and check if your WiFi network details need to be re-added using [M587](https://millenniummachines.github.io/docs/milo/manual/chapters/90_install_rrf/#configure-your-wifi-network).
* You may then reboot, and the machine will revert to the existing configuration in `network-default.g` or `network.g` (if you have one).
* Please see below for details of what is included in each release.

## Milo V1.5

### LDO-KIT-SCYLLA-V1.0-24V

#### Notes

For machines built from the LDO kit, upgraded with a BTT Scylla v1.0 mainboard, integrated TMC2160 drivers at 24v and the LDO supplied motors capable of 3A/phase.

#### Contains

| Component                | Source File(s)                           | Version         |
| ------------------------ | ---------------------------------------- | --------------- |
| RepRapFirmware           | `firmware_scylla1_0_h723.bin`             | 3.6.1   |
| DuetWiFiServer           | `WiFiModule_esp32.bin`            | 3.6.1   |
| DuetWebControl           | `DuetWebControl-SD.zip`                      | 3.6.1 |
| Configuration            | `milo-v1.5/common` and `milo-v1.5/ldo-kit-scylla-v1.0-24v` | v31.07.25-stable-dirty    |
| MillenniumOS             | `MillenniumOS-v0.5.0.zip`                      | 0.5.0  |

---

### LDO-KIT-SCYLLA-V1.0-48V

#### Notes

For machines built from the LDO kit, upgraded with a BTT Scylla v1.0 mainboard, integrated TMC2160 drivers at 48v and the LDO supplied motors capable of 3A/phase. Rapid feed-rates are significantly increased.

#### Contains

| Component                | Source File(s)                           | Version         |
| ------------------------ | ---------------------------------------- | --------------- |
| RepRapFirmware           | `firmware_scylla1_0_h723.bin`             | 3.6.1   |
| DuetWiFiServer           | `WiFiModule_esp32.bin`            | 3.6.1   |
| DuetWebControl           | `DuetWebControl-SD.zip`                      | 3.6.1 |
| Configuration            | `milo-v1.5/common` and `milo-v1.5/ldo-kit-scylla-v1.0-48v` | v31.07.25-stable-dirty    |
| MillenniumOS             | `MillenniumOS-v0.5.0.zip`                      | 0.5.0  |

---

### LDO-KIT-FLY-CDYV3

#### Notes

For machines built from the LDO kit using the Fly CDYv3, TMC2209 drivers and the LDO supplied motors capable of 3A/phase.

#### Contains

| Component                | Source File(s)                           | Version         |
| ------------------------ | ---------------------------------------- | --------------- |
| RepRapFirmware           | `firmware_cdy3_f4.bin`             | 3.6.1   |
| DuetWiFiServer           | `WiFiModule_esp32.bin`            | 3.6.1   |
| DuetWebControl           | `DuetWebControl-SD.zip`                      | 3.6.1 |
| Configuration            | `milo-v1.5/common` and `milo-v1.5/ldo-kit-fly-cdyv3` | v31.07.25-stable-dirty    |
| MillenniumOS             | `MillenniumOS-v0.5.0.zip`                      | 0.5.0  |

---

### REFERENCE-FLY-CDYV3

#### Notes

For machines built from the Millennium Machines BOM using the Fly CDYv3, TMC2209 drivers and smallest NEMA23 motors.

#### Contains

| Component                | Source File(s)                           | Version         |
| ------------------------ | ---------------------------------------- | --------------- |
| RepRapFirmware           | `firmware_cdy3_f4.bin`             | 3.6.1   |
| DuetWiFiServer           | `WiFiModule_esp32.bin`            | 3.6.1   |
| DuetWebControl           | `DuetWebControl-SD.zip`                      | 3.6.1 |
| Configuration            | `milo-v1.5/common` and `milo-v1.5/reference-fly-cdyv3` | v31.07.25-stable-dirty    |
| MillenniumOS             | `MillenniumOS-v0.5.0.zip`                      | 0.5.0  |

---

### REFERENCE-SKR3-EZ-5160

#### Notes

For machines using the SKR3-EZ (h723) with esp32 WiFi, external BTT 5160 drivers and 3A/phase or higher NEMA23 motors. **WARNING**: Do not use with other 5160 drivers unless they have the same sense resistor value of 0.022Ω!

#### Contains

| Component                | Source File(s)                           | Version         |
| ------------------------ | ---------------------------------------- | --------------- |
| RepRapFirmware           | `firmware_skr3ez_h723.bin`             | 3.6.1   |
| DuetWiFiServer           | `WiFiModule_esp32.bin`            | 3.6.1   |
| DuetWebControl           | `DuetWebControl-SD.zip`                      | 3.6.1 |
| Configuration            | `milo-v1.5/common` and `milo-v1.5/reference-skr3-ez-5160` | v31.07.25-stable-dirty    |
| MillenniumOS             | `MillenniumOS-v0.5.0.zip`                      | 0.5.0  |

---

