# Virt-Viewer Troubleshooting

## Black screen on connect

Check display device settings (QXL vs VirtIO GPU) and initial output.

## Connection refused

The VM may bind to 127.0.0.1 only — use an SSH tunnel or adjust the listen address.

## USB redirection disabled

Verify guest permissions and the USB redirection channels in the VM configuration.

Still stuck? See [Virt-Viewer](https://virt-viewer.com/).
