# Sharpa Avatar SDK

Sharpa Avatar SDK provides C++ and Python APIs, examples, and a backend service for integrating Sharpa AvatarExo Gloves into robotics applications.

## 📥 Download

The current release is [v1.8.1](https://github.com/sharpa-robotics/sharpa-avatar-sdk/releases/tag/v1.8.1).

For Ubuntu or Debian on amd64, download [avatar-sdk_1.8.1-2_amd64.deb](https://github.com/sharpa-robotics/sharpa-avatar-sdk/releases/download/v1.8.1/avatar-sdk_1.8.1-2_amd64.deb).

If you are installing Sharpa Avatar App 1.2.3, you do not need to download this SDK package separately. The App installer includes the same package for new installations without an existing SDK.

## 🚀 Install the SDK separately

For applications that use the SDK directly, open a terminal in the directory containing the downloaded `.deb`, then install it with APT:

```bash
sudo apt install ./avatar-sdk_1.8.1-2_amd64.deb
```

The SDK installs under `/opt/avatar-sdk/`. The backend executable is available at `/opt/avatar-sdk/bin/avatar-backend`.

## 📦 What the SDK provides

- Device discovery, connection management, and status.
- Wired and wireless glove connections.
- Joint and IMU data for supported integrations.
- C++ and Python APIs and examples.
- A backend service for applications that use the SDK data stream.

See the documentation and examples included with the release for API details and supported Python versions.

## 🔗 Compatibility

| Avatar SDK | Avatar App | Bundled firmware image | Notes |
|---|---|---|---|
| 1.8.1-2 | 1.2.3 | 2.0.8 | Current public release |

SDK v1.8.1 includes `AvatarG_Release_2.0.8.pkg` under `/opt/avatar-sdk/share/firmware/`. This is the firmware image supplied with the SDK, not a stated minimum device firmware version. Installing the SDK does not update the firmware on a connected glove. See the [firmware releases](https://github.com/sharpa-robotics/sharpa-avatar-ae01-firmware/releases) for firmware downloads and release notes.

## 📱 Use with Sharpa Avatar App

[Sharpa Avatar App](https://github.com/sharpa-robotics/sharpa-avatar-app/releases/tag/v1.2.3) is distributed separately. If no SDK is installed, App 1.2.3 installs its included `avatar-sdk 1.8.1-2` package, so App users only need to download the App installer. When updating an existing installation, the installer can install the matching SDK version from the configured Sharpa APT repository.

The SDK installation starts after the App package is installed and may finish shortly afterward. Follow the App README to check its installation status.

## ▶️ Check a standalone installation

```bash
avatar-backend --help
```

## 🔄 Update

For standalone SDK use, download the new package from [Releases](https://github.com/sharpa-robotics/sharpa-avatar-sdk/releases), then run `sudo apt install` with the path to that file.

For App use, follow the App release instructions. App upgrades can retrieve the matching SDK version from the Sharpa APT repository.

## ❌ Uninstall

```bash
sudo apt remove avatar-sdk
```

Removing the App does not automatically remove the SDK package.

## ⚠️ Requirements

- Ubuntu or Debian-based Linux.
- An architecture supported by the selected release.
- C++17 or later for C++ integrations.
- A Python version matching a binding included with the release, when using Python.

## 🔗 Related downloads

- [Sharpa Avatar App](https://github.com/sharpa-robotics/sharpa-avatar-app)
- [Sharpa Avatar Firmware](https://github.com/sharpa-robotics/sharpa-avatar-ae01-firmware)

## 📞 Support

For product support, contact [support@sharpa.com](mailto:support@sharpa.com).
