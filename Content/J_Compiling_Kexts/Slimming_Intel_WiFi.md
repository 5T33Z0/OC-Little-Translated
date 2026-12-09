# Compiling Slimmed `AirportItlwm` and `itlwm` Kexts

## Table of Contents

- [About](#about)
- [1. Identify the required Wi-Fi firmware](#1-identify-the-required-wi-fi-firmware)
- [2. Prepare the source code](#2-prepare-the-source-code)
- [3. Compile the kexts](#3-compile-the-kexts)
  - [3.1 Install Xcode](#31-install-xcode)
  - [3.2 Compile `AirportItlwm` and `itlwm`](#32-compile-airportitlwm-and-itlwm)
- [4. Test](#4-test)
- [Credits and Resources](#credits-and-resources)

---

## About

The size of the Intel Wi-Fi firmware kexts can be reduced significantly by removing unnecessary firmware. The resulting kexts contain only the firmware files required by your Intel Wi-Fi card, reducing their size by up to 16x depending on the used model.

If you only want to compile the latest versions of the Intel Wi-Fi kexts without slimming them down, consider using Chris1111's [Intel Wi-Fi KextsBuilder](https://github.com/chris1111/Wifi-Intel-KextsBuilder). It automatically downloads and builds the latest versions of the kexts.

> [!IMPORTANT]
>
> Slimming the firmware is entirely optional. It only reduces the size of the kexts and **does not** improve performance or compatibility. If you remove the wrong firmware file(s), your Wi-Fi device will fail to initialize.

---

## 1. Identify the required Wi-Fi firmware

To build slimmed-down, tailor-made versions of **AirportItlwm** and **itlwm** for your Intel Wi-Fi card, you first need to identify the firmware file required by your hardware. Once identified, remove all unused firmware files from the source code before compiling the kexts.

> [!NOTE]
>
> The screenshots in the original guide use the firmware files required by an **Intel AC 9560** Wi-Fi card. If you have a different Intel card, use the firmware file corresponding to your model instead.

### Identify your Wi-Fi firmware

- Run [IORegistryExplorer](https://github.com/utopia-team/IORegistryExplorer/releases).
- If you are using `AirportItlwm.kext`, search for `Airport`.
- Take note of the entry for `IOModel` (`iwm-…`).

![Airport](https://github.com/user-attachments/assets/53c10e65-cf57-495a-af53-55862480a9d6)

> [!IMPORTANT]
>
> The firmware identifier is only exposed when using `AirportItlwm.kext`. If you are currently using `itlwm.kext`, this won't work. In this case, use the table below to find the wireless firmware file(s) used by your Wi-Fi card.

**Intel Wi-Fi adapters and associated firmware files**

| Intel Wi-Fi Adapter(s) | Firmware file(s) |
| --- | --- |
| Centrino Wireless-N 1000 | `iwn-1000` |
| Centrino Wireless-N 1030 | `iwn-6030` |
| Centrino Wireless-N 105 | `iwn-105` |
| Centrino Wireless-N 135 | `iwn-135` |
| Centrino Wireless-N 2200 | `iwn-2000` |
| Centrino Wireless-N 2230 | `iwn-2030` |
| Centrino Advanced-N 6200 | `iwn-6000` |
| Centrino Ultimate-N 6300 | `iwn-6000` |
| Centrino Advanced-N 6230 | `iwn-6030` |
| Centrino Advanced-N 6235 | `iwn-6030` |
| Centrino Wireless-N + WiMAX 6150 | `iwn-6050` |
| Dual Band Wireless-N 7260 | `iwm-7260-17` |
| Dual Band Wireless-AC 7260 | `iwm-7260-17` |
| Dual Band Wireless-AC 7265 | `iwm-7265-17` |
| Dual Band Wireless-AC 3160 | `iwm-3160-17` |
| Dual Band Wireless-AC 3168 | `iwm-3168-29` |
| Dual Band Wireless-AC 8260 | `iwm-8000C-36` |
| Dual Band Wireless-AC 8265 | `iwm-8265-36` |
| Dual Band Wireless-AC 8275 | `iwm-8265-36` |
| Wireless-AC 9260 | `iwm-9260-46` |
| Wireless-AC 9461 / 9462 / 9560 | `iwm-9000-46` |
| Wi-Fi 6 AX200, Killer AX1650 (s/x) | `iwlwifi-cc-a0-68.ucode` |
| Wi-Fi 6 AX201, AX101, Killer AX1650i, Killer AX1675 (i/w) | `iwlwifi-QuZ-a0-hr-b0-68.ucode` |
| Wi-Fi 6 AX210, Killer AX1675x | `iwlwifi-ty-a0-gf-a0-68.ucode` + `iwlwifi-ty-a0-gf-a0.pnvm` |
| Wi-Fi 6E AX211, Killer AX1690 series | `iwlwifi-so-a0-gf-a0-68.ucode` + `iwlwifi-so-a0-gf-a0.pnvm` |

> [!TIP]
>
> For additional information about the naming scheme of Intel Wireless firmware files, check [Understanding Intel Wireless Firmware Names](/Content/J_Compiling_Kexts/Understanding_Intel_Wireless_Firmware_Names.md).

---

## 2. Prepare the source code

### Prepare the `itlwm` source code

- Download the [itlwm](https://github.com/OpenIntelWireless/itlwm) source code (click on **Code** and select **Download ZIP**).
- Unzip the file. An `itlwm-master` folder will be created.
- Run Terminal and enter:

  ```bash
  cd ~/Downloads/itlwm-master
  ```

- Download MacKernelSDK into the `itlwm-master` folder:

  ```bash
  git clone https://github.com/acidanthera/MacKernelSDK
  ```

- Leave the Terminal window open for later use.
- Download the **DEBUG** version of [Lilu](https://github.com/acidanthera/Lilu/releases), extract it, and place the kext in the `itlwm-master` folder.
- In Finder, navigate to `~/Downloads/itlwm-master/itlwm/firmware`.
- Delete every file except the `iwm-…` or `iwn-…` firmware file(s) required by your Intel Wi-Fi card.

> [!TIP]
>
> Instead of deleting unnecessary firmware files manually, you can also use Terminal. The following command deletes all firmware files *except* the one specified by `-name`. Adjust the firmware name to match the one required by your card before running it:
>
> ```bash
> find itlwm/firmware/ -type f ! -name 'iwm-7265-*' -delete
> ```

---

## 3. Compile the kexts

### 3.1 Install Xcode

- Download the correct version of [Xcode](https://xcodereleases.com/?scope=release) and extract it.
- Move the Xcode app to the **Applications** folder; otherwise, compiling might fail.

### 3.2 Compile `AirportItlwm` and `itlwm`

Enter the following commands (the lines without `#`) in Terminal and execute them one by one to build both `itlwm` and `AirportItlwm` kexts:

- Navigate to the `itlwm` folder (if it is not your working directory already):

  ```bash
  cd ~/Downloads/itlwm-master
  ```

- Remove generated firmware (if present):

  ```bash
  rm include/FwBinary.cpp
  ```

- Generate firmware:

  ```bash
  xcodebuild -project itlwm.xcodeproj -target fw_gen -configuration Release -sdk macosx
  ```

- Build the kexts:

  ```bash
  xcodebuild -alltargets -configuration Release
  ```

Once building is completed, the kexts will be located under `~/Downloads/itlwm-master/itlwm/build/Release`.

![Compiled Wi-Fi kexts](https://github.com/user-attachments/assets/719630a7-54db-4c3e-b214-770dd24302a3)

---

## 4. Test

- Copy the newly compiled `AirportItlwm.kext` and/or `itlwm.kext` to `EFI/OC/Kexts`, replacing the existing versions.
- Reboot.
- Check whether Wi-Fi is still working. If not, you probably used an incorrect firmware file. Revert to the prebuilt kexts from the [OpenIntelWireless repository](https://github.com/OpenIntelWireless/itlwm).

> [!IMPORTANT]
>
> - `itlwm.kext` requires the [HeliPort](https://github.com/OpenIntelWireless/HeliPort) app to connect to Wi-Fi hotspots.
> - If you are having issues with the slimmed kexts, use the precompiled versions from the OpenIntelWireless repository instead.

---

## Credits and Resources

- Original guide by [dreamwhite](https://github.com/dreamwhite).
- Intel Wi-Fi firmware from Linux: [linux-firmware repository](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git).
- Linux Wireless documentation for Intel Wi-Fi: [iwlwifi documentation](https://wireless.docs.kernel.org/en/latest/en/users/drivers/iwlwifi.html).