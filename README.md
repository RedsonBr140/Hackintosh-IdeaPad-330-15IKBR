# Hackintosh EFI -- IdeaPad 330-15IKBR

![OpenCore](https://img.shields.io/badge/OpenCore-1.0.6-blue) ![macOS](https://img.shields.io/badge/macOS-Sequoia_15.7.2-orange) ![Status](https://img.shields.io/badge/Status-Working-brightgreen)

## ⚠️ Important

- This is **NOT** a guide. Use the official [Dortania](https://dortania.github.io/getting-started/) guide for proper setup.
- This EFI is tailored to **my exact hardware**. Your results may vary.
- Contributions are welcome.

# 💻 Hardware Specifications

| **Component** | **Details**                                                     |
| ------------- | --------------------------------------------------------------- |
| **CPU**       | 2.2GHz Intel Core i3-8130U (Kaby Lake-R)                        |
| **GPU**       | Intel UHD Graphics 620                                          |
| **RAM**       | 8GB DDR4 2133 MHz (4GB onboard + 4GB)                           |
| **SSD**       | 256GB KINGSTON SA400S37240G                                     |
| **Displays**  | 15.6" 1366x768 (Internal) + 21.5" 1080p LG 22MP410B             |
| **Wi-Fi/BT**  | **Intel AC 3165** _(default Qualcomm QCA9377 is not supported)_ |
| **Ethernet**  | Realtek RTL8111                                                 |
| **Audio**     | Realtek ALC230 (layout-id=20)                                   |
| **Input**     | PS2 Keyboard & ELAN TrackPad                                    |

# 📷 Screenshots

![About This Mac](Screenshots/AboutThisMac.png)
![My Kexts](Screenshots/ExtensionsHackintool.png)
![Sound page on Hackintool](Screenshots/AudioHackintool.png)
![USB Page on Hackintool](Screenshots/USBHackintool.png)
![PCIe Page on Hackintool](Screenshots/PCIeHackintool.png)

# 🚦 Compatibility Overview

## ✅ **Fully Working**

- ✔️ **Intel UHD 620** --- graphics acceleration OK
- ✔️ **HDMI output**
- ✔️ **ELAN Trackpad** --- gestures OK
- ✔️ **PS/2 Keyboard**
- ✔️ **USB ports**
- ✔️ **Audio (ALC230)**
- ✔️ **Ethernet (RTL8111 v2.4.2)**
- ✔️ **Wi-Fi (Intel AC3165)**

## ⚠️ **Partially Working / Untested**

- 💤 **Sleep** --- _not tested yet_

## ❌ **Not Working**

- ⛔ **DRM** --- normal for Intel iGPU
- 📡 **Bluetooth** --- Didn't bother getting it to work

# 🌐 Network Status

- **Ethernet:** Working perfectly (RTL8111 v2.4.2).
- **Wi-Fi:** Working perfectly (Intel AC3165, the default QCA9377 is **not supported**)
