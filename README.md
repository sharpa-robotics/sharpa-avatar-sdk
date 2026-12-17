# Sharpa Avatar SDK

Sharpa Avatar SDK provides C++ and Python APIs, examples, and a backend service for integrating Sharpa AvatarExo Gloves into robotics applications.

## 📥 Download

The current release is [v2.0.0](https://github.com/sharpa-robotics/sharpa-avatar-sdk/releases/tag/v2.0.0).

Run `dpkg --print-architecture` and choose the matching package.

- **amd64** — [avatar-sdk_2.0.0-8_amd64.deb](https://github.com/sharpa-robotics/sharpa-avatar-sdk/releases/download/v2.0.0/avatar-sdk_2.0.0-8_amd64.deb)
- **arm64** — [avatar-sdk_2.0.0-8_arm64.deb](https://github.com/sharpa-robotics/sharpa-avatar-sdk/releases/download/v2.0.0/avatar-sdk_2.0.0-8_arm64.deb)

If you are installing Sharpa Avatar App 1.3.0, you do not need to download this SDK package separately. The App installer includes the same package for new installations without an existing SDK.

## 🚀 Install the SDK separately

For applications that use the SDK directly, open a terminal in the directory containing the downloaded `.deb`, then install it with APT:

```bash
sudo apt install "./avatar-sdk_2.0.0-8_$(dpkg --print-architecture).deb"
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
| 2.0.0-8 | 1.3.0 | 2.0.8 and 2.1.0 (.pkg) | Current public release |
| 1.8.1-2 | 1.2.3 | 2.0.8 | Previous public release |

SDK v2.0.0 includes `AvatarG_Release_2.0.8.pkg` and `AvatarG_Release_2.1.0.pkg` under `/opt/avatar-sdk/share/firmware/`. Installing the SDK does not update the firmware on a connected glove. See the [firmware releases](https://github.com/sharpa-robotics/sharpa-avatar-ae01-firmware/releases) for firmware downloads and release notes.

## 📱 Use with Sharpa Avatar App

[Sharpa Avatar App](https://github.com/sharpa-robotics/sharpa-avatar-app/releases/tag/v1.3.0) is distributed separately. If no SDK is installed, App 1.3.0 installs its included `avatar-sdk 2.0.0-8` package, so App users only need to download the App installer.

The SDK installation starts after the App package is installed and may finish shortly afterward. Follow the App README to check its installation status.

## ▶️ Check a standalone installation

```bash
avatar-backend --help
```

## Read robot joint angles with Python

The installed sample reads 22 retargeted robot joint angles per hand. Use CPython 3.10–3.13 on amd64 or arm64. Plug in the USB dongle, power on a paired glove, and close the Avatar App or any standalone backend using the dongle.

For a right glove, run this command from any directory:

```bash
python3 /opt/avatar-sdk/share/sample/python/avatar_example.py --side RIGHT
```

Bend one finger at a time. The terminal updates a line labeled `[RIGHT]` with angles in degrees for the thumb, index, middle, ring, and pinky fingers. Press **Ctrl+C** to stop.

Use `--side LEFT` for a left glove. With both gloves connected, omit `--side` to display both hands. The sample loads `/opt/avatar-sdk/share/sdk_config.json` by default. To select another configuration, pass its path before the side option:

```bash
python3 /opt/avatar-sdk/share/sample/python/avatar_example.py /path/to/sdk_config.json --side LEFT
```

## 🔄 Update

For standalone SDK use, download the new package from [Releases](https://github.com/sharpa-robotics/sharpa-avatar-sdk/releases), then run `sudo apt install` with the path to that file.

For App use, follow the App release instructions. The desktop App manages its paired SDK during an update.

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
