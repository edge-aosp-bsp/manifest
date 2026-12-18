# Release Notes
## Android* 17 Base BSP Reference Release for Edge Platforms (supporting Intel® Core™ Series 3 processor (Code Named Wildcat Lake))
Engineering Candidate 1 

December 2026

# 1.0 Introduction

This document provides release specific information about the Android* 17 Base BSP reference release supported on Intel® Core™ Series 3 processor (Code Named Wildcat Lake) running Android* 17 in a bare-metal OS environment.

>**Note:**
>The versions of the Android Common Kernel and AOSP open-source software components referenced in this release represent the Intel-validated baseline for the platform. Customers are encouraged to evaluate and integrate updates to these open-source components as they become available from the open-source community.

For instructions on building and loading Android* OS, refer to the Android* 17 Base BSP Reference Release for Edge Platforms (supporting Intel® Core™ Series 3 processor (Code Named Wildcat Lake)) Getting Started Guide [Android* 17 Base BSP Reference Release Getting Started Guide ](https://github.com/edge-aosp-bsp/manifest/blob/BM_BSP_2026_Q4_V1_A17/stable-build/A17/Getting_Started.md).

# Terminology

| Term | Description |
|------|-------------|
| ADB | Android Debug Bridge |
| AOSP | Android Open Source Project |
| AVB | Android Verified Boot |
| BM | Bare Metal refers to an Android system that runs without a hypervisor |
| BSP | Board Support Package |
| CODEC | Coder-Decoder |
| CRB | Customer Reference Board |
| DP | DisplayPort |
| EC | Engineering Candidate |
| HDMI | High-Definition Multimedia Interface |
| IFWI | Integrated Firmware Image |
| ISV | Independent Software Vendor |
| NVMe | Non-Volatile Memory Express |
| OSV | Operating System Vendor |
| RDC | Resource and Documentation Center |
| RVP | Reference Validation Platform |
| TEE | Trusted Execution Environment |
| WCL | Intel® Core™ Series 3 processor (Code Named Wildcat Lake) |


## Intended Audience

This document is intended for OSVs/ISVs interested in using Android* 17 Base BSP Reference Release for Edge Platforms (supporting Intel® Core™ Series 3 processor (Code Named Wildcat Lake)) to enable their customers.

## Customer Support

Contact your Intel representative for support or submit an issue to
[premiersupport.intel.com](http://premiersupport.intel.com/).


# 2.0 Best-Known Configuration

This section shows the compatible hardware and software configuration for this release.

## Hardware Configuration

1. CRB: WCL DDR5 Embedded CRB
2. Processor: Intel® Core™ Series 3 processor (Code Named Wildcat Lake)


# Release Information

This section contains general release information for BSP.

### Engineering Candidate 1 - Current

---

## Software Configuration
1. EC1 Manifest File: [BM_BSP_2026_Q4_V1_A17.xml](https://github.com/edge-aosp-bsp/manifest/blob/BM_BSP_2026_Q4_V1_A17/stable-build/A17/BM_BSP_2026_Q4_V1_A17.xml)
2. UEFI Reference BIOS:
   - Release Notes & Package for Wildcat Lake [Kit Number: 926367](https://www.intel.com/content/www/us/en/secure/design/confidential/software-kits/kit-details.html?kitId=926367)

## Release Version
| Type                | Description |
| ------------------- | ----------- |
| Release Version     | Engineering Candidate 1  |
| Build Target        | caas-userdebug, caas-user |
| WCL Tested Hardware | WCL DDR5 Embedded CRB and Intel® Core™ Series 3 processor (Code Named Wildcat Lake) |
| Android Version     | android-17.0.0_r1  |
| Kernel Version      | 6.18.38     |

## Product Features
#### List of Product Features

| Feature Category | Feature | Availability |
|------------------|---------|--------------|
| Connectivity | Intel Wi-Fi* 6 and 7 | Yes |
| Connectivity | Bluetooth® 5.3 and 5.4 | Yes |
| ADB | ADB over Ethernet | Yes |
| Media | Video playback | Yes |
| Display | eDP | Yes |
| Display | DP over USB Type-C | Yes |
| Display | Dual Display | Yes |
| Audio | Audio - Onboard CODEC | Yes |
| Audio | Audio - USB 3.1 | Yes |
| Audio | Audio - USB-C | Yes |
| Audio | Audio - Bluetooth® | Yes |
| USB | USB-C | Yes |
| USB | USB 3.2 | Yes |
| USB | USB 2.0 | Yes |
| Ethernet | Ethernet | Yes |
| I/O | USB | Yes |
| I/O | Serial Port | Yes |
| Storage | NVMe | Yes |
| Touch | eDP Touch | Yes |
| Camera | USB | Yes |
| Boot | Fast Boot / Secure Boot / AVB | Yes |
| OTA | OTA Enabled | Yes |
| Location | Static location service via API | Yes |
| Security | Security-Trusty-TEE | [1] No |
| Virtualization | AVF | [1] No |

[1]Disclaimer: This features will be available in future release

## Known Issues
| Issue ID | Description |
|----------|-------------|
| NIACP3-1773 | HDMI & DP Audio output is not working |
| NIACP3-1759 | Independent content does not work on multiple displays |
| NIACP3-1757 | ADB reboot recovery command fails to boot into Recovery mode |
| NIACP3-1756 | Intel Codec2 HW codecs (c2.intel.*) not enumerated – only software codecs available |
| NIACP3-1741 | eDP touch is not working on the eDP panel |
| NIACP3-1672 | Inconsistent disconnection observed while using Wi-Fi 6 module |
| NIACP3-1790 | Android intermittently fails to boot after adb reboot with only a DisplayPort monitor connected. |

## Reference Documents

| Documentation on GitHub | Document No./Location |
|---------|------------------------|
| Android* 17 Base BSP Reference Release for Edge Platforms (supporting Intel® Core™ Series 3 processor (Code Named Wildcat Lake)) Getting Started Guide | [GitHub](https://github.com/edge-aosp-bsp/manifest/blob/BM_BSP_2026_Q4_V1_A17/stable-build/A17/Getting_Started.md)         |
| Android Manifest File (supporting Intel® Core™ Series 3 processor (Code Named Wildcat Lake))                                                          | [GitHub](https://github.com/edge-aosp-bsp/manifest/blob/BM_BSP_2026_Q4_V1_A17/stable-build/A17/BM_BSP_2026_Q4_V1_A17.xml) |

Log in to the Resource and Documentation Center
([rdc.intel.com](https://www.intel.com/content/www/us/en/resources-documentation/developer.html))
to search for and download the document numbers listed in the following
table. Contact your Intel field representative for access.

> **Note:**
> Third-party links are provided as a reference only. Intel does not control or audit third-party benchmark data or the websites referenced in this document. You should visit the referenced website and confirm whether the referenced data are accurate. 

| Documentation on Intel RDC | Document No./Location |
|---------|------------------------|
| Intel® Core™ Series 3 processor (Code Named Wildcat Lake) Reference UEFI BIOS/IFWI | [926367](https://www.intel.com/content/www/us/en/secure/design/confidential/software-kits/kit-details.html?kitId=926367) |

# Disclaimer

You may not use or facilitate the use of this document in connection
with any infringement or other legal analysis concerning Intel products
described herein. You agree to grant Intel a non-exclusive, royalty-free
license to any patent claim thereafter drafted which includes subject
matter disclosed herein.

No license (express or implied, by estoppel or otherwise) to any
intellectual property rights is granted by this document.

All information provided here is subject to change without notice.
Contact your Intel representative to obtain the latest Intel product
specifications and roadmaps.

The products described may contain design defects or errors known as
errata which may cause the product to deviate from published
specifications. Current characterized errata are available on request.

Copies of documents which have an order number and are referenced in
this document may be obtained by calling 1-800-548-4725 or visiting the
[Intel Resource and Documentation
Center](https://www.intel.com/content/www/us/en/resources-documentation/developer.html).

Intel technologies\' features and benefits depend on system
configuration and may require enabled hardware, software or service
activation. Performance varies depending on system configuration. No
product or component can be absolutely secure. Check with your system
manufacturer or retailer or learn more at
[intel.com](http://intel.com/).

The Bluetooth® word mark and logos are registered trademarks owned by
Bluetooth SIG, Inc. and any use of such marks by Intel Corporation is
under license.

© Intel Corporation. Intel, the Intel logo, and other Intel marks are
trademarks of Intel Corporation or its subsidiaries. Other names and
brands may be claimed as the property of others.
