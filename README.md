<div align="center">

# Virt-Viewer

**Reference and troubleshooting notes for SPICE and VNC virtual machine displays**

![Guide](https://img.shields.io/badge/Guide-Unofficial-lightgrey)
![Platform](https://img.shields.io/badge/Platform-Windows%20%C2%B7%20Linux-informational)

</div>

---

Virt-Viewer is a lightweight client for connecting to virtual machine displays over SPICE and VNC protocols. This repository collects practical setup notes, connection checks and configuration references.

> **Unofficial guide repository:** This repository is an independent guide maintained for learning purposes. It is not affiliated with the original developers or trademark owners. For full guides and updates, visit [Virt-Viewer](https://virt-viewer.com/).

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Quick Start](#quick-start)
- [How to Use](#how-to-use)
- [Documentation](#documentation)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Links](#links)
- [Disclaimer](#disclaimer)

## Overview

Virt-Viewer is a lightweight client for connecting to virtual machine displays over SPICE and VNC protocols. This repository collects practical setup notes, connection checks and configuration references.

## Features

- SPICE and VNC display connections
- USB redirection support
- Clipboard sharing with guest agent
- Display scaling and fullscreen modes
- Concise verification checklists

## Quick Start

1. Confirm whether your VM exposes a spice:// or vnc:// endpoint.
2. Check the exact port and firewall rules on the host.
3. Launch Virt-Viewer with the connection URI.
4. Install SPICE guest tools inside the VM for clipboard and scaling.

Full details are in the [Installation Guide](docs/installation.md).

## How to Use

- Connect using the spice:// or vnc:// URI for your VM.
- Use an SSH tunnel when the VM only listens on localhost.
- Verify TLS/certificate settings for encrypted SPICE ports.

See the [Usage Guide](docs/usage.md) for more detail.

## Documentation

| Guide | Description |
| --- | --- |
| [Installation](docs/installation.md) | Step-by-step setup |
| [Usage](docs/usage.md) | Everyday use and tips |
| [FAQ](docs/faq.md) | Common questions, answered |
| [Troubleshooting](docs/troubleshooting.md) | Fixes for common problems |

## FAQ

**SPICE or VNC?**
SPICE offers better performance and features; VNC is simpler and widely supported.

**Why is clipboard not working?**
The spice-vdagent service usually needs to be running inside the guest.

**Where are full guides?**
Step-by-step guides are maintained on the website below.

More answers are in the [FAQ](docs/faq.md).

## Troubleshooting

- **Black screen on connect:** Check display device settings (QXL vs VirtIO GPU) and initial output.
- **Connection refused:** The VM may bind to 127.0.0.1 only — use an SSH tunnel or adjust the listen address.
- **USB redirection disabled:** Verify guest permissions and the USB redirection channels in the VM configuration.

## Links

- [Virt-Viewer](https://virt-viewer.com/) — guide website

## Disclaimer

This is an independent educational guide. All trademarks and software belong to their respective owners. Always download software from official sources and follow the applicable terms and local laws.
