# Virt-Viewer Reference & Troubleshooting Notes

Practical setup notes, connection checks, and configuration references for **Virt-Viewer**, with full step-by-step guides hosted on [virt-viewer.com](https://virt-viewer.com/).

## Overview

This repository stores concise reference notes for connecting to virtual machine displays over SPICE and VNC protocols without relying on bloated walkthroughs. Full usage guides, platform notes, and troubleshooting checklists are maintained at [virt-viewer.com](https://virt-viewer.com/).

## Clean Visual Standards

All images placed inside `docs/screenshots/` follow strict documentation rules:
- Captured directly from clean local test environments.
- Free of external watermarks, third-party site names, competitor logos, or unrelated browser bars.
- Cropped cleanly to show only the relevant connection dialog, display setting, or status view.

### Included Visuals

- `docs/screenshots/virt-viewer-connection-dialog.webp` — Initial connection prompt and protocol URI format (`spice://` / `vnc://`).
- `docs/screenshots/virt-viewer-display-settings.webp` — Display scaling, fullscreen, and multi-monitor configuration view.
- `docs/screenshots/virt-viewer-usb-redirection.webp` — USB device redirection menu and active session check.

## Basic Connection Verification Steps

1. **Check Protocol & Host Port:** Confirm whether the guest VM exposes a `spice://` or `vnc://` endpoint and verify the exact port number before launching the client.
2. **Test Local Port Reachability:** Verify that the host firewall allows traffic on the assigned display port (typically `5900+`) or configure an SSH tunnel for remote hosts.
3. **Verify TLS / Certificate Configuration:** When connecting over encrypted SPICE ports, confirm that the CA certificate path and host subject name match the server configuration.
4. **Confirm Guest Agent & Display Scaling:** Install the SPICE guest tools inside the virtual machine if automatic resolution resizing or clipboard sharing does not respond.

## Common Connection Issues

- **Black Screen on Connect:** Usually caused by mismatched display device settings (QXL vs. VirtIO GPU) or an uninitialized guest display output.
- **Connection Refused Error:** Often indicates the VM is bound to `127.0.0.1` only on the hypervisor rather than an accessible interface or SSH tunnel.
- **Clipboard or Resolution Resize Not Working:** Happens when the `spice-vdagent` service is missing or stopped inside the guest OS.
- **USB Redirection Disabled:** Requires elevated permissions or matching USB redirection channels in the VM XML definition.

## Documentation & Upstream Attribution

- Reference guides and troubleshooting articles: [https://virt-viewer.com/](https://virt-viewer.com/)
- Note: Virt-Viewer is an open-source client utility developed within the `virt-manager` / SPICE ecosystem. This repository contains independent technical documentation and verification notes.
