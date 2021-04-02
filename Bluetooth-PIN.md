To enable pairing with a PIN code instead of Simple Secure Pairing mode, the following steps are required:

1. Change `sspmode 1` to `sspmode 0` in `/etc/systemd/system/bthelper@.service.d/override.conf`
2. Add ` --pin /etc/bluetooth/pin.conf` to the `ExecStart` line in `/etc/systemd/system/bthelper@.service.d/override.conf`
3. Add a file `/etc/bluetooth/pin.conf` which contains PIN code for the devices:

`AA:BB:CC:DD:EE:FF 1234` (replace `AA:BB:CC:DD:EE:FF` with your Bluetooth devices's Mac address or `*` to use PIN `1234` for all devices)

Disclaimer: this does not work on iOS devices, so you need to try yourself if this works with your setup.