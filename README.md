# Meizu 18X (m2172) firmware

Firmware files for booting and testing mainline Linux on the Meizu 18X.

The `firmware/` directory mirrors paths under `/lib/firmware`.

Included:

- `qcom/sm8250/meizu/m2172/*.mbn` for remoteproc, Venus, and GPU zap firmware
- `qcom/sdx55m/*` for the external SDX55M modem boot chain
- `qcom/a650_*` for Adreno A650
- `ath11k/QCA6390/hw2.0/*` for WiFi
- `qca/ht*` for Bluetooth
- `aw882xx_*.bin` and `aw_cali.bin` for AW88264 audio

Install:

```sh
sudo cp -a firmware/. /lib/firmware/
```

Verify the local copy:

```sh
sha256sum -c manifest.sha256
```
