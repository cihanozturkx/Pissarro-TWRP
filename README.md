## ⟳ Pissarro TWRP
- Android 13 (MIUI & HyperOS) Only
- Removed AVB and encryption
- Fixes dm-verity corruption at the kernel level
- Always use stock vbmeta images
- Do not flash Magisk or APatch from recovery. Always patch image from app and flash boot.img with fastboot.

## ❌ Not Supported
- Encryption
- Android 11/12

## ⬇️ Installation (MIUI & HyperOS)
- Download boot.img
- fastboot flash boot_ab boot.img
- Use RO2RW and DFE to disable AVB and encryption in your super.img
- Format data
- Reboot

## 🔄 Installation on a kernel that already includes TWRP/OFOX
- If you have installed Magisk before it will be wiped
- Download twrp-raw image
- From recovery choose - install ramdisk
- Choose twrp-raw
- Reboot

## 🔬 Not Tested
- Android 15/16/17+ ROMs
- Custom ROMs
- Custom Kernels

## 📱 Device List
- Redmi Note 11 Pro+ 5G
- Redmi Note 11 Pro
- Redmi Note 11 Pro+
- Xiaomi 11i
- Xiaomi 11i Hypercharge

## 📝 Notes
- LK image has hardcoded verifications. To bypass dm-verity corruption you need to use a custom LK.img (like Kaeru) or RO2RW and DFE NEO.
- There are no recovery partition for Pissarro, it's in the boot image.
