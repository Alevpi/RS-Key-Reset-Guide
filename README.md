# RS-Key reset guide

Русская версия: [README_RU.md](README_RU.md).

This guide covers installing the RS-Key command-line tools, identifying the device, performing an applet/offboarding reset, and verifying the result on Windows PowerShell.

> **Warning:** Offboarding is irreversible. It deletes credentials and secrets stored by the device, including FIDO passkeys and the FIDO seed. Back up anything you need before proceeding.

## 1. Install the required programs

Install:

1. **Python 3.10 or newer** — https://www.python.org/downloads/windows/
   - During installation, enable the Python launcher (`py`).
2. **Git for Windows** — https://git-scm.com/download/win

Open PowerShell. Download the RS-Key source repository and install its CLI:

```powershell
git clone https://github.com/TheMaxMur/RS-Key.git "$HOME\RS-Key"
py -m pip install --user "$HOME\RS-Key\tools"
$RSK = Join-Path (py -c "import sysconfig; print(sysconfig.get_path('scripts', 'nt_user'))") "rsk.exe"
& $RSK --version
```

If the repository folder already exists, update it instead of cloning again:

```powershell
git -C "$HOME\RS-Key" pull
py -m pip install --user --upgrade "$HOME\RS-Key\tools"
$RSK = Join-Path (py -c "import sysconfig; print(sysconfig.get_path('scripts', 'nt_user'))") "rsk.exe"
```

## 2. Connect the key and identify its serial number

1. Disconnect other FIDO security keys. Connect only the RS-Key you intend to reset.
2. Run PowerShell **as Administrator**.
3. Display the device information:

```powershell
& $RSK status
```

Find the line:

```text
serial     : df32307794047799
```

The value after `serial :` is the device serial number. The example above is illustrative: use the serial printed by your own device.

You can also list connected RS-Key devices:

```powershell
& $RSK inventory list
```

The inventory output identifies a device as `device <serial>`. Connect keys one at a time when identifying a particular device. Use the RS-Key serial shown by the CLI, not the USB VID/PID, AAGUID, or firmware version.

**Important:** Copy the serial exactly. The offboarding confirmation must contain this exact value.

## 3. Run the reset (offboarding)

The guided reset clears the supported applets while leaving the firmware installed.

```powershell
& $RSK offboard
```

Read the warning displayed by the CLI. It describes the data that will be erased. The program then asks for a confirmation in this exact format:

```text
OFFBOARD <device-serial>
```

Replace `<device-serial>` with the serial obtained in step 2. For example, if the CLI reported `df32307794047799`, enter:

```text
OFFBOARD df32307794047799
```

Do not copy the example serial unless it is actually the serial of your key.

Follow the CLI prompts. For a screenless device, the CLI may ask you to unplug and reconnect the key so the FIDO factory reset occurs within the required 10-second power-up window. Reconnect it promptly and, when prompted for device presence, press the **BOOT** button on the key.

Keep this RS-Key as the only connected FIDO key during the reset. The guided process may request more than one touch; press BOOT whenever the CLI asks.

### Optional: reset without a receipt

```powershell
& $RSK offboard --no-receipt
```

This still performs the destructive offboarding operation. It skips the preflight/checkpoint and signed receipt workflow; it does **not** limit the operation to FIDO and does not make the reset reversible. Prefer the standard command unless you specifically need no receipt.

## 4. Verify the reset

After the operation finishes, run:

```powershell
& $RSK status
```

Check the output for the FIDO state, especially:

- `clientPin` — whether a FIDO PIN is still configured;
- `has_seed` — whether the FIDO seed is still present.

Also review the applet results printed by offboarding. A reset is complete only when the FIDO factory-reset step reports success and the resulting status confirms the expected state. If the CLI reports an error, or `clientPin: True` / `has_seed: True` remains, do not treat the FIDO reset as successful. Some other applets may already have been wiped; verify before repeating any destructive operation.

## 5. Full-flash erase (advanced; different operation)

The separate `rsk-wipe` utility erases the entire flash, including firmware, configuration/KV data, and secrets. It is not the normal FIDO PIN recovery procedure. It requires building the utility for the exact board and flashing the correct RAM image; the firmware must then be installed again.

Use the official project instructions only: [rsk-wipe README](https://github.com/TheMaxMur/RS-Key/tree/main/rsk-wipe).

Do not use a wipe image built for a different board or flash size.

## Official project documentation

- [RS-Key source and releases](https://github.com/TheMaxMur/RS-Key)
- [Fleet / offboarding guide](https://github.com/TheMaxMur/RS-Key/blob/main/docs/guides/fleet.md)
- [FIDO2 guide](https://github.com/TheMaxMur/RS-Key/blob/main/docs/guides/fido2.md)
- [Full-flash wipe utility](https://github.com/TheMaxMur/RS-Key/tree/main/rsk-wipe)
