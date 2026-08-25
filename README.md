# Redmi Note 11S (miel/fleur) - Bootloader Unlock via MTKClient
### No Mi Account · No 168h Wait · No Mi Unlock Tool

Tested on **Redmi Note 11S** (`miel`, reports `fleur` LK) running **HyperOS / MIUI 14+**, SoC **MT6781 (Helio G96)**, Android 13 EEA.

---

## Why this works

Xiaomi's bootloader lock has **two independent layers**:

| Layer | Location | Tool |
|---|---|---|
| `seccfg` partition | MTK standard lock (`lock_state`) | `mtk da seccfg unlock` |
| RPMB | Xiaomi's RSA `mi_check_magic` verification | `mtk da rpmb e` |

`seccfg unlock` alone is not enough - fastboot will still report `unlocked: no` and refuse `flashing unlock`. You need to erase the RPMB region too. Both layers must be cleared.

---

## Requirements

- [MTKClient](https://github.com/codefl0w/mtkclient-windows-installer) v2.1.4+ (Windows or Linux)
- `platform-tools` (adb/fastboot) with [Xiaomi Driver](https://xiaomidriver.com/xiaomi-driver-v2.0/)
- USB cable
- Phone

---

## Step 0 - Check compatibility

Boot to fastboot and run:
```
fastboot getvar version-bootloader
```
If the result starts with `fleur-` → you're good to go.

---

## Step 1 - Enter BROM mode

Power off the phone. Hold **Vol+ and Vol-** simultaneously, then plug the USB cable. MTKClient should detect the device automatically. You can release the buttons when you have the connect sound. 

---

## Step 2 - Backup RPMB (do not skip)

```bash
python mtk.py da rpmb r rpmb_backup.bin
```

Keep this file safe. It's your only way back if something goes wrong.

---

## Step 3 - Find the RPMB sector

```bash
python mtk.py da rpmb r rpmb_dump.bin
```

Then find the magic string:
```bash
# Linux
grep -boa "Jz8PNRUF" rpmb_dump.bin

# Windows (Python)
python -c "
data = open('rpmb_dump.bin','rb').read()
idx = data.find(b'Jz8PNRUF')
print(f'Sector = {idx // 256}')
"
```

On MT6781 (Helio G96) this is always **sector 57344**.

---

## Step 4 - Erase RPMB lock region

Re-enter BROM mode (unplug, power off, Vol+ + Vol- + USB).

```bash
python mtk.py da rpmb e --sector 57344 --sectors 4
```

Expected output:
```
XFlashExt - Done erasing rpmb
```

> **Windows note:** If you get `struct.error: unpack requires a buffer of 12 bytes`, run this step on Linux (Live USB or WSL2 + usbipd-win). All other steps work fine on Windows.

---

## Step 5 - Unlock seccfg

Re-enter BROM mode again.

```bash
python mtk.py da seccfg unlock
```

Expected output:
```
DaHandler - Device is already unlocked
```

(This is correct - it means both layers are now cleared.)

---

## Step 6 - Verify

Reboot to fastboot:
```bash
fastboot reboot bootloader
fastboot getvar unlocked
```

Expected:
```
unlocked: yes
```

Then reboot normally. The phone will show **"MI Unlock status: Unlocked"** in Settings → About → MIUI version.

> ⚠️ Sometimes a factory reset will happen on first boot. Back up your data beforehand.

---

## Partition backups (recommended before anything)

```bash
python mtk.py r seccfg seccfg.bin
python mtk.py r nvram nvram.bin
python mtk.py r nvdata nvdata.bin
python mtk.py r proinfo proinfo.bin
python mtk.py r boot_a boot_a.img
python mtk.py r boot_b boot_b.img
python mtk.py r vendor_boot_a vendor_boot_a.img
python mtk.py r vendor_boot_b vendor_boot_b.img

# All in one :
python mtk.py r seccfg,nvram,nvdata,proinfo,boot_a,boot_b,vendor_boot_a,vendor_boot_b seccfg.bin,nvram.bin,nvdata.bin,proinfo.bin,boot_a.img,boot_b.img,vendor_boot_a.img,vendor_boot_b.img

```

---

## Relock

```bash
python mtk.py da seccfg lock
```

---

## Credits

- [bkerler/mtkclient](https://github.com/bkerler/mtkclient) - the exploit and DA toolchain
- [Jz8Root/xiaomi-hyperos-bootloader-unlock](https://github.com/Jz8Root/xiaomi-hyperos-bootloader-unlock) - RPMB method research
- XDA community - cross-device validation

---

## Disclaimer

This is provided for educational purposes. You are solely responsible for what you do with your device.
