# Thor and Xavier System Installation

[Project home](../README.md) · [简体中文](jetson-setup.zh-CN.md) · [Download the bilingual Word guide](jetson-setup-bilingual.docx?raw=true)

The platform contains one Thor device and four Jetson AGX Xavier devices. This guide covers operating system installation, initial account setup, and version checks for the platform’s base environment. The installation procedures follow NVIDIA’s official documentation.

![Xavier rover, USRP B210 radio and Thor edge server](../media/testbed.png)

*Figure 3 of the [paper](../paper/where-should-models-run.pdf) shows one rover. The full testbed has four Xavier nodes.*

| Item | Xavier | Thor |
| --- | --- | --- |
| Number of devices | 4 | 1 |
| Ubuntu on checked device | 20.04.6 LTS | 24.04.3 LTS |
| Jetson Linux on checked device | R35.6.5 | R38.4.0 |
| Corresponding JetPack release | 5.1.7 | 7.1 |
| Installation method | SDK Manager on Ubuntu 20.04 | USB installer prepared on Windows |

The system versions in the table were queried on one Xavier and the Thor device. The NVIDIA release pages below provide the corresponding Jetson Linux and JetPack versions.

[NVIDIA · Jetson Linux 35.6.5 / JetPack 5.1.7](https://developer.nvidia.com/embedded/jetson-linux-r3565)

[NVIDIA · JetPack 7.1 / Jetson Linux 38.4](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.1)

## 1. Prerequisites

For Xavier, prepare an Ubuntu 20.04 host, a compatible NVIDIA SDK Manager release, an NVIDIA account, a USB data cable, the device power supply, and network access.

For Thor, prepare a Windows PC, the selected Jetson ISO, a USB drive, and the device power supply. The procedure below follows the official installation method using a display and keyboard.

> **Back up required files before installation. Flashing modifies the target storage, and writing an installer image erases the selected USB drive. Confirm the selected device before proceeding.**

## 2. Flash Xavier with SDK Manager

### Step 1 · Prepare the host

On the Ubuntu 20.04 host, install an NVIDIA SDK Manager release compatible with the intended JetPack version. Launch it and sign in with an NVIDIA account.

### Step 2 · Connect the device

Connect power and a USB data cable. On the NVIDIA AGX Xavier Developer Kit, the flashing connector is the USB-C port next to the power button. Provide network access for downloads and any later component installation.

### Step 3 · Enter Force Recovery Mode

For the official kit with hardware buttons, start with the device powered off. Hold Force Recovery, press and release Power, then release Force Recovery.

```sh
lsusb
```

Run this command on the Ubuntu host. Check for an enumerated NVIDIA USB device and confirm that SDK Manager detects the target Xavier.

[NVIDIA · R35.6.5 Quick Start, USB connection and recovery](https://docs.nvidia.com/jetson/archives/r35.6.5/DeveloperGuide/IN/QuickStart.html)

### Step 4 · Flash the system

Select Jetson AGX Xavier and the intended JetPack release. Review components and licenses. At the flashing prompt, choose manual recovery setup, select the storage device for system installation, and start flashing. Wait for the process to complete.

### Step 5 · Complete initial setup

Create the user account and finish system setup, unless these settings were preconfigured in SDK Manager. Flashing the OS and installing SDK components are separate stages. If required, continue component installation after the device has booted and network access is available.

### Step 6 · Verify each device

Run the commands in Section 4 on the device to check its system versions. Use the same installation workflow for the remaining Xavier devices and check each device individually.

[NVIDIA · SDK Manager installation workflow](https://docs.nvidia.com/sdk-manager/install-with-sdkm-jetson-direct-flash/index.html)

SDK Manager screens and available options vary with the tool and JetPack release. Use the options applicable to the selected Xavier release.

## 3. Install the Thor system from USB

Prepare the Thor USB installer on a Windows PC. These steps use the balenaEtcher example from NVIDIA’s guide.

### Step 1 · Download the selected image

Obtain a Thor-compatible Jetson ISO from NVIDIA. The current system runs R38.4.0, corresponding to JetPack 7.1. Select this release when reproducing the current system environment.

[NVIDIA · JetPack 7.1 downloads and release information](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.1)

### Step 2 · Prepare the installer

On Windows, write the ISO to a USB drive with an image-writing tool. In the official balenaEtcher example, select the image and USB drive, then write and validate. Copying the ISO as an ordinary file does not create the documented bootable installer.

### Step 3 · Boot the installer

Attach the USB installer, display, keyboard, and power supply. Boot Thor. If necessary, press Esc at the NVIDIA logo and select the USB installer in UEFI Boot Manager.

### Step 4 · Install and initialize

Check the intended NVMe target and follow the installer. After installation, remove the USB installer, boot the installed system, and create the user account. Follow the screens for the selected ISO release.

[NVIDIA · Thor Quick Start, USB installation and first boot](https://docs.nvidia.com/jetson/agx-thor-devkit/user-guide/latest/quick_start.html)

### Step 5 · Check the installed system

Run the version commands in Section 4 on Thor. Check the Jetson Linux and Ubuntu versions and retain the outputs.

### Image selection experience

The initial installation attempt using the newest image available at the time encountered errors. Following forum advice, an earlier image was used successfully. The current system runs Jetson Linux R38.4.0, corresponding to JetPack 7.1. For reinstallation on a device that previously ran another release, consult NVIDIA’s UEFI and ISO compatibility guidance below.

[NVIDIA · Thor UEFI and ISO compatibility](https://docs.nvidia.com/jetson/agx-thor-devkit/user-guide/latest/twa_uefi_iso_compatibility.html)

## 4. Verification

### Run on each Jetson device

```sh
cat /etc/nv_tegra_release
cat /etc/os-release
cat /proc/device-tree/model; echo
dpkg-query -W nvidia-jetpack
```

These commands query Jetson Linux, Ubuntu, the device model, and the nvidia-jetpack metapackage. A missing metapackage does not establish whether individual components such as CUDA are installed. Record the L4T version independently.

| Check | Observed Xavier | Observed Thor |
| --- | --- | --- |
| Jetson Linux | R35, REVISION 6.5 | R38, REVISION 4.0 |
| Ubuntu | 20.04.6 LTS | 24.04.3 LTS |

### Basic completion criteria

The device boots normally, the created account can log in, and a terminal can display system versions. Check network access when downloading or deploying software requires it.

### Troubleshooting

If Xavier is not detected, check the data cable, flashing port, recovery mode, and lsusb output. If Thor does not boot the installer, verify image writing and the UEFI boot entry. For installation errors, save the full log and check image/firmware compatibility.

---

Next, follow the [private 5G guide](private-5g.md) to check the data path from Xavier to Thor.
