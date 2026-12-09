# Build a custom IntelBTUnified kext

No Xcode required. Only the Command Line Tools are needed.

- Download and extract the [**IntelBTUnified**](https://github.com/laguillo/IntelBTUnified) source code.
- Open Terminal and enter the following commands:
  ```bash
  # Navigate to the kext source directory
  cd ~/Downloads/IntelBTUnified-main

  # Download build dependencies
  make deps

  # Build with selected firmware files only (example)
  make FW="ibt-18-16-1.*"
  ```
- Replace `ibt-18-16-1.*` with your desired firmware identifier. The wildcard matches both `.sfi` and `.ddc` files.
- The resulting `IntelBTUnified.kext` will be located in:
  ```text
  ~/Downloads/IntelBTUnified-main/build/
  ```
- Add the kext to `EFI/OC/Kexts` and your `config.plist` (or create an OC Snapshot with ProperTree)
- Save your config.plist, reboot your system and test it.

> [!NOTE]
> 
> If you change the firmware selection after a previous build, run `make clean` before rebuilding.
