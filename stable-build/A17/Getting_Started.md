# Getting Started Guide
## Android* 17 Base BSP Reference Release for Edge Platforms (supporting Intel® Core™ Series 3 processor (Code Named Wildcat Lake))
Engineering Candidate 1

December 2026

# Introduction

This document provides instructions for building and loading Android\* 17 on Intel® Core™ Series 3 processor (Code Named Wildcat Lake) for Edge Platforms.

>**Note:**
>The versions of the Android Common Kernel and AOSP open-source software components referenced in this release represent the Intel-validated baseline for the platform. Customers are encouraged to evaluate and integrate updates to these open-source components as they become available from the open-source community.

You are recommended to review the release information before proceeding
with this Getting Started Guide. For release information, notes, and
references, refer to the following documents:

* Android* 17 Base BSP Reference Release for Edge Platforms (supporting Intel® Core™ Series 3 processor (Code Named Wildcat Lake)) Release Notes (Published in [GitHub](https://github.com/edge-aosp-bsp/manifest/blob/BM_BSP_2026_Q4_V1_A17/stable-build/A17/README.md))

# Terminology

| Term                  | Description                                                            |
| --------------------- | ---------------------------------------------------------------------- |
| adb                   | Android Debug Bridge                                                   |
| AOSP                  | Android Open-Source Project                                            |
| BIOS                  | Basic Input/Output System                                              |
| BM                    | Bare Metal refers to an Android system that runs without a hypervisor. |
| BSP                   | Board Support Package                                                  |
| CRB                   | Customer Reference Board                                               |
| EC                    | Engineering Candidate                                                  |
| Git                   | Git — Version control system                                           |
| HDA                   | High-Definition Audio                                                  |
| IFWI                  | Intel Firmware Interface                                               |
| ISO                   | ISO image — Disk image format                                          |
| ISV                   | Independent Software Vendor                                            |
| LTS                   | Long-Term Support                                                      |
| NIC                   | Network Interface Card                                                 |
| NVMe                  | Non-Volatile Memory Express                                            |
| OS                    | Operating System                                                       |
| OSV                   | Operating System Vendor                                                |
| PCH‑IO                | Platform Controller Hub — I/O Configuration                            |
| RDC                   | Resource and Documentation Center                                      |
| RVP                   | Reference Validation Platform                                          |
| SELinux               | Security-Enhanced Linux                                                |
| TCC                   | Intel® Time Coordinated Computing                                      |
| TEE                   | Trusted Execution Environment                                          |
| UEFI                  | Unified Extensible Firmware Interface                                  |
| USB                   | Universal Serial Bus                                                   |
| VMX                   | Virtual Machine Extensions                                             |
| VT-d                  | Virtualization Technology for Directed I/O                             |
| WCL                   | Intel® Core™ Series 3 processor (Code Named Wildcat Lake)              |

## Intended Audience

This document is intended for OSVs/ISVs interested in using Android* 17 Base BSP Reference Release for Edge Platforms (supporting Intel® Core™ Series 3 processor (Code Named Wildcat Lake)) to enable their customers.

## Customer Support

Contact your Intel representative for support or submit issues to
[premiersupport.intel.com](http://premiersupport.intel.com/).

# Overview and Prerequisites

Android\* BSP is a reference implementation used for testing hardware feature enablement. This document provides step-by-step instructions for building the Android Bare Metal image and installing it on the Intel® Core™ Series 3 processor (Code Named Wildcat Lake) platforms.

## Requirements

### **Build Host Machine**
* A **64-bit development workstation** running the Ubuntu\* 22.04 (Jammy Jellyfish) operating system.
* **Python version 3.6 or later**. This requirement aligns with the latest repo command released by Google.
* At least **400GB of free disk space** on the workstation is required to check out the source code and store build artifacts. 
* **64 GB of RAM** is recommended. 

### **Supported Intel® Platforms for Edge Platforms**
* The target system must contain the latest supported silicon from the following platform:
  - Intel® Core™ Series 3 processor (Code Named Wildcat Lake)
* A minimum of **400 GB of storage**. 
* Flashed with the latest IFWI corresponding to the target platform:
  - Use Reference UEFI BIOS/IFWI version 4260_56 (MR1). See [Document Number: 926367](https://www.intel.com/content/www/us/en/secure/design/confidential/software-kits/kit-details.html?kitId=926367)
* **High-speed network** connectivity.

### Notes:

1. Although Android* is typically built using a GNU/Linux* or macOS* operating system, Intel recommends building the Android images on Ubuntu* 22.04. For setup instructions for other operating systems, refer to the [**“Establishing a Build Environment”**](https://source.android.com/docs/setup/start/requirements) section on the AOSP website.

2. Ensure that all Android build prerequisites are met before starting the build process.


## Set up the Build Environment

The Android source code is distributed across multiple Git\* repositories. The
repo tool simplifies the process of managing and synchronizing those repositories. Refer to the
[Git Setup for Build Environment](#git-setup-for-build-environment) if you need to set up Git on your build machine.

1.  Create a local bin/ directory, download the repo tool to that directory, and make the binary executable with the following commands:

```bash
mkdir -p ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
export PATH=~/bin:$PATH
```

2.  Install the following required packages on your 64-bit Ubuntu 22.04 LTS development workstation before the building the Android BSP:
```bash
sudo apt-get update
sudo apt-get install -y wget openjdk-8-jdk git ccache automake \
   lzop bison gperf build-essential zip curl \
   zlib1g-dev g++-multilib python3-networkx \
   libxml2-utils bzip2 libbz2-dev libbz2-1.0 \
   libghc-bzlib-dev squashfs-tools pngcrush \
   schedtool dpkg-dev liblz4-tool make optipng maven \
   libssl-dev bc bsdmainutils gettext python3-mako \
   libelf-dev sbsigntool dosfstools mtools efitools \
   python3-pystache git-lfs python-is-python3 flex clang \
   fakeroot ncurses-dev xz-utils cryptsetup-bin \
   apt-transport-https ca-certificates curl lsb-release \
   rsync vim kmod glslang-tools \
   software-properties-common cpio python3-pip ninja-build \
   cutils cmake pkg-config xorriso mtools libjson-c-dev file pigz

sudo apt-get install -y python-six libncurses5 
git lfs install

sudo pip3 install meson==1.8.3 mako==1.1.0 dataclasses pycryptodome ply==3.11 pyyaml

# OneAPI Integration support has been added
# but it has dependencies which need to be installed on the build environment

wget -O- https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB  \
   | gpg --dearmor | sudo tee /usr/share/keyrings/oneapi-archive-keyring.gpg > /dev/null && \
   echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.gpg] https://apt.repos.intel.com/oneapi all main" \
   | sudo tee /etc/apt/sources.list.d/oneAPI.list

sudo dpkg --add-architecture i386
sudo -E apt update

sudo -E apt install -y \
  intel-oneapi-ipp-devel-2021.10 \
  intel-oneapi-mkl-devel-2021.1.1 \
  intel-oneapi-ipp-devel-32bit-2021.10 \
  intel-oneapi-mkl-devel-32bit-2021.1.1
```

> **Note:**
> If you encounter network connectivity issues, you can use the following commands
> to bypass using network proxy settings. To disable proxy settings:

```bash
unset no_proxy
unset NO_PROXY
export no_proxy=localhost
export NO_PROXY=localhost
```
In some cases, the system may use the system default no_proxy configuration. To override this behavior, set a dummy no_proxy value.
After updating the no_proxy settings, run apt commands using the -E option:

```bash
sudo -E apt update
sudo -E apt install … 
```

## Download and Build the Source Code

This section outlines the procedures for downloading the Android source code using the specified manifest and for building the Android BSP.

The release manifest is available in the [GitHub](https://github.com/edge-aosp-bsp/manifest/blob/BM_BSP_2026_Q4_V1_A17/stable-build/A17/) repository.

The manifest for this release is **BM_BSP_2026_Q4_V1_A17.xml**

1.  Download the manifest: **BM_BSP_2026_Q4_V1_A17.xml**

```bash 
mv BM_BSP_2026_Q4_V1_A17.xml ~/.
```
2.  Create a working directory.
```bash 
mkdir ~/android-bm
cd ~/android-bm
```
3.  Download the source code from the manifest. For the latest on the branch:
```bash
# For the latest on the branch:
repo init -u https://github.com/edge-aosp-bsp/manifest.git

# copy the manifest to .repo/manifests
mkdir .repo/manifests
cp ~/BM_BSP_2026_Q4_V1_A17.xml .repo/manifests/.

repo init -u https://github.com/edge-aosp-bsp/manifest.git -m BM_BSP_2026_Q4_V1_A17.xml

# Sync the repositories
repo sync -c --force-sync -j16
repo forall -c git lfs pull

```

> **Note:**
> The `repo sync` process may take an extended amount of time to complete.
> This behavior is expected and should not be interpreted as a system crash.
>
> You can use the `-j` flag to specify the number of parallel processes for
> `repo sync` to speed up the build. Adjust the value based on the number of
> available CPU cores, and remove the flag if you encounter issues. For example, `repo sync -c --force-sync -j16`

## Build Instructions

Build the image from the source code based on the instructions below.
```bash
# Prepare build environment
source build/envsetup.sh

# Build target can be caas-user or caas-userdebug
lunch caas-userdebug

# Start the build
make flashfiles BASE_LINUX_INTEL_LTS2025_KERNEL=true -j16

# If the build fails with:
# FAILED: out/target/product/caas/.publish_vertical_done
# mkdir: './pub': Read-only file system
#
# To fix this error add BUILD_BROKEN_SRC_DIR_IS_WRITABLE=true to make command and rebuild
# make flashfiles BASE_LINUX_INTEL_LTS2025_KERNEL=true BUILD_BROKEN_SRC_DIR_IS_WRITABLE=true -j16
```

### Build Output
The generated build output files are available at the following directory:

```bash
# build output
find out -name *.tar.gz
out/target/product/caas/caas-releasefile-userdebug.iso.tar.gz
out/target/product/caas/caas-releasefiles-userdebug.tar.gz

cd ~/android-bm/out/target/product/caas/
ls -l

# Note:	The file is available in this path: 
# ~/android-bm/out/target/product/caas/
```

# Android\* Image Flashing and Boot-Up

This section describes the steps required to configure the BIOS and prepare the USB drive for flashing the image to the board.

## BIOS Settings 

Verify that the BIOS settings match the values in the following table. These values are the default settings for the supported IFWI versions.

Press the appropriate BIOS setup key (for example F2, Del, or F12) during startup to access the BIOS Setup menu.

### BIOS Configuration

| Name                       | Menu                                                     | Setting     |
| -------------------------- | -------------------------------------------------------- | ----------- |
| Intel (VMX) Virtualization | Intel Advanced Menu → CPU Configuration                  | Enabled     |
| VT-d                       | Intel Advanced Menu → System Agent (SA) Configuration    | Enabled     |
| Intel® TCC Mode            | Intel Advanced Menu → Intel® Time Coordinated Computing  | Disabled    |
| #AC Split Lock             | Intel Advanced Menu → Intel® Time Coordinated Computing  | Disabled    |
| OnBoard NIC                | Intel Advanced Menu → PCH‑IO configuration → EFI Network | OnBoard NIC |


> **Note:**
> The steps may vary depending on the BIOS.
>
> Intel® TCC Mode and #AC Split Lock are disabled by default because they are intended for real-time/deterministic workloads and are not required for standard Android BSP bring-up; leave them disabled unless your use case specifically requires TCC.

## Flash Image to USB Drive

There are two steps to flash **caas-flashfile-userdebug.iso.zip** to the system. 

> **Note:**
> This example uses the userdebug build. You can use the variant that matches your build.

### Step 1: Flash Image to the USB Drive

On a Windows\* machine, use Rufus or similar tool to create a bootable USB stick from **caas-flashfile-userdebug.iso.zip** to USB drive. The Rufus app can be downloaded from <https://rufus.ie/en/>

First, extract the caas-flashfile-userdebug.iso.zip file.

#### Select the ISO Image to Flash

<p align="center">
  <img src="../../media/image1.png" alt="Select the ISO Image to Flash"/>
</p>

#### Example of Flashing in Progress

<p align="center">
  <img src="../../media/image2.png" alt="Example of Flashing in Progress">
</p>

#### Flashing Completed

<p align="center">
  <img src="../../media/image3.png" alt="Flashing Completed">
</p>

Alternatively, on Ubuntu, you can also use the dd command.

**[IMPORTANT NOTICE]** Replace the /dev/sdc in the following example with the target USB device node name.

```bash
cd ~/android-bm/out/target/product/caas/
unzip caas-flashfile-userdebug.iso.zip
dd if=./caas-flashfile-userdebug.iso of=/dev/sdc bs=1024M  
#(takes 1-3 minutes depending on USB speed)

```

### Step 2: Boot the System into Android

1. Insert the USB drive into the board.
2. Press **F2** while booting the device.
3. Select the USB drive to boot as shown below. Navigate to:  
   
   **Boot Maintenance → Boot Option Menu → Change Boot Order**
4. Set the USB drive as the first boot option. Save the changes (**Fn + F4**) and exit the BIOS (select **Continue**).

#### BIOS Settings to Change Boot Order

![BIOS Settings to Change Boot Order](../../media/image4.png)

5. Press UP arrow, PG UP, RIGHT, or HOME to proceed with installation.

#### Installer Screen

![Installer Screen](../../media/image5.png)

6. This action starts the Android installation process. 

**Android Installation Progress**

![Android Installation Progress](../../media/image6.png)

7. After the installation completes, remove the USB drive and reboot the system. The device completes the installation and
boots into Android.

#### Android Home Screen

![Android Home Screen](../../media/image7.png)



## Git Setup for Build Environment
Git must be set up on your build machine to run repo init. Use the command below as a guideline:  

\# Setup git config with your name and email ID. Add proxy settings if behind a firewall  

```bash
cd /home/$USER  
vi /home/$USER/.gitconfig  
```

\# Append the following lines to .gitconfig file  
```
[user]  
    email = <your email>  
    name = <your name>  
[http]  
    proxy = <http_proxy>  
[https]  
    proxy = <https_proxy>  
```
Create a symbolic link for Python 3 in the ‘/usr/bin’ directory.
sudo ln -sf /usr/bin/python3 /usr/bin/python

# Developer Guide for Static Location Service

This section provides guidance for application developers to read or write the device's static configured location.

## Location Provider

The Location provider name to be used in LocationManager API calls while reading the location:

```java
"static"
```

---

## Read the Location

It can be used by applications to determine the location of the device.

### Required Android Permission

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

### Sample Code

```java
LocationManager lm = (LocationManager)getSystemService(LocationManager.class);

Location location = lm.getLastKnownLocation("static");

if (location != null) {

    double lat = location.getLatitude();
    double lon = location.getLongitude();

    Log.d("STATIC_PROVIDER", "Lat=" + lat + " Lon=" + lon);
}
```

---

## Write / Update the Location

It is used by manageability applications to statically configure the device location at the time of provisioning.

> This feature is supported only for privileged/system applications.

### Required Permission

```xml
<uses-permission android:name="android.permission.LOCATION_HARDWARE" />
```

### Sample Code

```java
IBinder binder = ServiceManager.getService("location_control");

ILocationControlService service = ILocationControlService.Stub.asInterface(binder);

service.setHalLocation(12.9716, 77.5946);
```

---
## Reference Documents

| Documentation on GitHub                                                                                                                                                                                        | Document No./Location                                                             |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Android* 17 Base BSP Reference Release for Edge Platforms (supporting Intel® Core™ Series 3 processor (Code Named Wildcat Lake)) Release Notes | [GitHub](https://github.com/edge-aosp-bsp/manifest/blob/BM_BSP_2026_Q4_V1_A17/stable-build/A17/README.md)         |
| Android Manifest File (supporting Intel® Core™ Series 3 processor (Code Named Wildcat Lake))                                                            | [GitHub](https://github.com/edge-aosp-bsp/manifest/blob/BM_BSP_2026_Q4_V1_A17/stable-build/A17/) |

Log in to the Resource and Documentation Center ([rdc.intel.com](https://www.intel.com/content/www/us/en/resources-documentation/developer.html)) to search for and download the document numbers listed in the following table. Contact your Intel field representative for access.

> **Note:**
> Third-party links are provided as a reference only. Intel does not control or audit third-party benchmark data or the websites referenced in this document. You should visit the referenced website and confirm whether the referenced data are accurate. 


| Documentation on Intel RDC                                                                                                                                                                              | Document No./Location                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Intel® Core™ Series 3 for Edge Platforms UEFI Reference BIOS/IFWI (4260_56) MR1 | [926367](https://www.intel.com/content/www/us/en/secure/design/confidential/software-kits/kit-details.html?kitId=926367) |


# Disclaimer

You may not use or facilitate the use of this document in connection with any infringement or other legal analysis concerning Intel products described herein. You agree to grant Intel a non-exclusive, royalty-free license to any patent claim thereafter drafted which includes subject
matter disclosed herein.

No license (express or implied, by estoppel or otherwise) to any intellectual property rights is granted by this document.

All information provided here is subject to change without notice. Contact your Intel representative to obtain the latest Intel product specifications and roadmaps.

The products described may contain design defects or errors known as errata which may cause the product to deviate from published specifications. Current characterized errata are available on request.

Copies of documents which have an order number and are referenced in this document may be obtained by calling 1-800-548-4725 or visiting the [Intel Resource and Documentation Center](https://www.intel.com/content/www/us/en/resources-documentation/developer.html). 

Intel technologies\' features and benefits depend on system configuration and may require enabled hardware, software or service activation. Performance varies depending on system configuration. No product or component can be absolutely secure. Check with your system
manufacturer or retailer or learn more at [intel.com](http://intel.com/).

The Bluetooth® word mark and logos are registered trademarks owned by Bluetooth SIG, Inc. and any use of such marks by Intel Corporation is under license.

© Intel Corporation. Intel, the Intel logo, and other Intel marks are trademarks of Intel Corporation or its subsidiaries. Other names and brands may be claimed as the property of others.
