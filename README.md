# Apex X ROM for Google Pixel Tablet (tangorpro)

Custom Android ROM based on **Evolution X** for the Google Pixel Tablet, with custom "Apex X" branding.

## Features
- 🎨 **Evolution X Features** - All Evox tweaks, Pixel-exclusive features, Monet theming
- 🔒 **December 2025 Security Patches** - Using Evolution X bq2 manifest
- 📱 **Android 16** - Latest Android version
- ✨ **Apex X Branding** - Custom branding throughout the ROM

## Build Status
[![Build Status](https://github.com/dapperdal/apex-x-builder/actions/workflows/selfhosted.yml/badge.svg)](https://github.com/dapperdal/apex-x-builder/actions)

## Related Repositories
| Repository | Description |
|------------|-------------|
| [apex-x-builder](https://github.com/dapperdal/apex-x-builder) | Build system (forked from crave_aosp_builder) |
| [local_manifests_tangorpro](https://github.com/dapperdal/local_manifests_tangorpro) | Device-specific manifest files |

## Build Configuration
- **Base ROM:** Evolution X (bq2 branch)
- **Device Trees:** Evolution X bka branch
- **Target Device:** Google Pixel Tablet (tangorpro)
- **Build Type:** userdebug
- **Build Infrastructure:** GitHub Actions + [foss.crave.io](https://foss.crave.io)

## Installation
1. Download the latest build from [Crave Dashboard](https://foss.crave.io) or GitHub Releases
2. Boot into recovery mode
3. Apply update via ADB sideload:
   ```bash
   adb sideload Apex-X-tangorpro-*.zip
   ```
4. Reboot and enjoy!

## Credits
- [Evolution X](https://github.com/Evolution-X) - Base ROM
- [LineageOS](https://github.com/LineageOS) - Device support
- [crave_aosp_builder](https://github.com/sounddrill31/crave_aosp_builder) - Build system
- [AnierinB](https://github.com/AnierinB) - Evolution X Tensor device maintainer
