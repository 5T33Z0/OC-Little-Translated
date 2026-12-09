# Compiling Slimmed `IntelBluetoothFirmware` Kext

## Table of Contents

- [About](#about)
- [1. Identify the required Bluetooth firmware](#1-identify-the-required-bluetooth-firmware)
  - [1.1 Check IORegistryExplorer (primary method)](#11-check-ioregistryexplorer-primary-method)
  - [1.2 If `fw_name` is missing](#12-if-fw_name-is-missing)
  - [1.3 If your card is not listed in the table](#13-if-your-card-is-not-listed-in-the-table)
  - [1.4 If firmware is still not shown](#14-if-firmware-is-still-not-shown)
- [2. Prepare the source code](#2-prepare-the-source-code)
- [3. Compile the kext](#3-compile-the-kext)
  - [3.1 Install Xcode](#31-install-xcode)
  - [3.2 Compile `IntelBluetoothFirmware`](#32-compile-intelbluetoothfirmware)
- [4. Test](#4-test)
- [Credits and Resources](#credits-and-resources)

---

## About

The size of the Intel Bluetooth firmware kext can be reduced significantly by removing unnecessary firmware. The resulting kext contains only the firmware files required by your Intel Bluetooth device, reducing its size by up to 16x depending on the used model.

If you only want to compile the latest version of the Intel Bluetooth kext without slimming it down, consider using Chris1111's [Intel Wi-Fi KextsBuilder](https://github.com/chris1111/Wifi-Intel-KextsBuilder), which automatically downloads and builds the latest versions of the kexts.

> [!IMPORTANT]
> Slimming the firmware is entirely optional. It only reduces the size of the kext and **does not** improve performance or compatibility. If you remove the wrong firmware file(s), your Bluetooth device will fail to initialize.

---

## 1. Identify the required Bluetooth firmware

The diagram below shows the decision path for identifying the Bluetooth firmware used by your Intel card.

<img width="1536" height="1024" alt="identifyitlbtfw" src="https://github.com/user-attachments/assets/e770b9b8-eb16-40e3-b4c5-e18180dd5e6f" />

### 1.1 Check IORegistryExplorer (primary method)

- Open **IORegistryExplorer**.
- Search for `firmware`.
- This should bring the `IntelBluetoothFirmware` entry into focus.
- Look for the `fw_name` property.
- If `fw_name` is present, use the listed firmware and continue with [Compile the kext](#32-compile-intelbluetoothfirmware).

### 1.2 If `fw_name` is missing

The `fw_name` field might be empty:

![Bluetooth firmware property](https://github.com/user-attachments/assets/d2395b61-7a11-4494-97ec-439c26de2962)

Check whether your Intel Wi-Fi/Bluetooth card is listed in the firmware mapping table below. If it is, use the corresponding firmware files.

<details>
<summary><strong>Intel Bluetooth firmware mapping table</strong> (Click to reveal)</summary>

| Intel Wi-Fi Card | Bluetooth Firmware Files |
| --- | --- |
| Intel 8260 | `ibt-11-5.sfi` + `ibt-11-5.ddc` |
| Intel 8265 | `ibt-12-16.sfi` + `ibt-12-16.ddc` |
| Intel 9460 / 9560 (var 0 rev 1) | `ibt-17-0-1.sfi` + `ibt-17-0-1.ddc` |
| Intel 9460 / 9560 (var 16 rev 1) | `ibt-17-16-1.sfi` + `ibt-17-16-1.ddc` |
| Intel 9160 / 9260 (var 0 rev 1) | `ibt-18-0-1.sfi` + `ibt-18-0-1.ddc` |
| Intel 9160 / 9260 (var 16 rev 1) | `ibt-18-16-1.sfi` + `ibt-18-16-1.ddc` |
| Intel AX201 (var 0 rev 0) | `ibt-19-0-0.sfi` + `ibt-19-0-0.ddc` |
| Intel AX201 (var 0 rev 1) | `ibt-19-0-1.sfi` + `ibt-19-0-1.ddc` |
| Intel AX201 (var 0 rev 4) | `ibt-19-0-4.sfi` + `ibt-19-0-4.ddc` |
| Intel AX201 (var 16 rev 4) | `ibt-19-16-4.sfi` + `ibt-19-16-4.ddc` |
| Intel AX201 | `ibt-19-240-1.sfi` + `ibt-19-240-1.ddc` |
| Intel AX201 | `ibt-19-240-4.sfi` + `ibt-19-240-4.ddc` |
| Intel AX201 (var 32 rev 0) | `ibt-19-32-0.sfi` + `ibt-19-32-0.ddc` |
| Intel AX201 (var 32 rev 1) | `ibt-19-32-1.sfi` + `ibt-19-32-1.ddc` |
| Intel AX201 (var 32 rev 4) | `ibt-19-32-4.sfi` + `ibt-19-32-4.ddc` |
| Intel 22161 (var 0 rev 3) | `ibt-20-0-3.sfi` + `ibt-20-0-3.ddc` |
| Intel 22161 (var 1 rev 3) | `ibt-20-1-3.sfi` + `ibt-20-1-3.ddc` |
| Intel 22161 (var 1 rev 4) | `ibt-20-1-4.sfi` + `ibt-20-1-4.ddc` |
| Intel AX210 | `ibt-0041-0041.sfi` + `ibt-0041-0041.ddc` |

For the complete list, check the [Debian firmware-iwlwifi package](https://packages.debian.org/bullseye/firmware-iwlwifi).

</details>

### 1.3 If your card is not listed in the table

- Download [DebugEnhancer.kext](https://github.com/acidanthera/DebugEnhancer).
- Place it in `EFI/OC/Kexts`.
- Add it to `config.plist`.
- Reboot macOS.

Then:

- Open Terminal and run:

  ```bash
  sudo dmesg | grep ibt
  ```

- Look for output like:

  ```text
  Found device firmware: ibt-XX-XX.sfi / ibt-XX-XX.ddc
  ```

- Record both firmware files.

**Example:**

![dmesg firmware output](https://github.com/user-attachments/assets/acb73cc1-a001-42dc-bb3b-0baf549ab2a4)

### 1.4 If firmware is still not shown

- Boot into a **Linux Live system**. I like to use a USB flash drive created with [Ventoy](https://www.ventoy.net/en/index.html) to boot directly from a Linux ISO.
- Run:

  ```bash
  sudo dmesg | grep ibt
  ```

- Example output:

  ![Linux dmesg output](https://github.com/user-attachments/assets/d8fc5324-e1f1-438c-8902-b4c0c8d09ef0)

- Use those files for your kext build.

---

## 2. Prepare the source code

### Prepare the `IntelBluetoothFirmware` source code

- Download the [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) source code (click on **Code** and select **Download ZIP**).
- Unzip the file. An `IntelBluetoothFirmware-master` folder will be created.
- Run Terminal and enter:

  ```bash
  cd ~/Downloads/IntelBluetoothFirmware-master
  ```

- Download MacKernelSDK into the `IntelBluetoothFirmware-master` folder:

  ```bash
  git clone https://github.com/acidanthera/MacKernelSDK
  ```

- Leave the Terminal window open for later use.
- Download the **DEBUG** version of [Lilu](https://github.com/acidanthera/Lilu/releases), extract it, and place the kext in the `IntelBluetoothFirmware-master` folder.
- In Finder, navigate to `~/Downloads/IntelBluetoothFirmware-master/IntelBluetoothFirmware/fw`.
- In the `fw` folder, delete all firmware files except the two files (`ibt-….ddc` and `ibt-….sfi`) required by your card.
- If present, also delete `FwBinary.cpp` from `IntelBluetoothFirmware-master/IntelBluetoothFirmware`.

---

## 3. Compile the kext

### 3.1 Install Xcode

- Download the correct version of [Xcode](https://xcodereleases.com/?scope=release) and extract it.
- Move the Xcode app to the **Applications** folder; otherwise, compiling might fail.

### 3.2 Compile `IntelBluetoothFirmware`

Enter the following commands (the lines without `#`) in Terminal and execute them one by one to build the IntelBluetoothFirmware kext:

- Navigate to the IntelBluetoothFirmware folder:

  ```bash
  cd ~/Downloads/IntelBluetoothFirmware-master
  ```

- Build the kext:

  ```bash
  xcodebuild -alltargets -configuration Release
  ```

The compiled kexts will be located under `~/Downloads/IntelBluetoothFirmware-master/build/Release`.

![Compiled Bluetooth kexts](https://github.com/user-attachments/assets/c9be468e-11fa-475e-9fb8-c7d7b3a348e2)

---

## 4. Test

- Copy the newly compiled `IntelBluetoothFirmware.kext` to `EFI/OC/Kexts`, replacing the existing version.
- Reboot.
- Check whether Bluetooth is still working. If not, you probably used an incorrect firmware file. Revert to the prebuilt kexts from the [OpenIntelWireless repository](https://github.com/OpenIntelWireless/IntelBluetoothFirmware).

> [!IMPORTANT]
> If you are having issues with the slimmed kext, use the precompiled version from the OpenIntelWireless repository instead.

---

## Credits and Resources

- Original guide by [dreamwhite](https://github.com/dreamwhite).
- Intel Bluetooth firmware from Linux: [linux-firmware repository](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git).
- For the complete firmware file list, see the [Debian firmware-iwlwifi package](https://packages.debian.org/bullseye/firmware-iwlwifi).

