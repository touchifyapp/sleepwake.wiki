On some computers (eg: laptops), **wake timers** are disabled to avoid impacting battery life. This tutorial will show you how to enable or disable wake timers.

❗ `sleepwake` needs **Wake Timers** to be `Enabled` to run correctly.

# Option 1: using Power Options

1. Open the **advanced power settings** of a **power plan** you want to enable or disable wake timers for.
2. Expand `Sleep` then `Allow wake timers`.
3. Select `Enabled` *(default on battery)*, `Disabled` or `Important Wake Timers Only` *(default plugged in)*.
4. Click on `OK`

# Option 2: using the Command Prompt

1. Open a command prompt.
2. Copy and paste the command(s) below you want to use into the command prompt, and press `Enter` after each command.

### Plugged-in

```bash
# Disable wake timers when the computer is plugged-in
powercfg /SETACVALUEINDEX SCHEME_CURRENT 238c9fa8-0aad-41ed-83f4-97be242c8f20 bd3b718a-0680-4d9d-8ab2-e1d2b4ac806d 0

# Enable wake timers when the computer is plugged-in
powercfg /SETACVALUEINDEX SCHEME_CURRENT 238c9fa8-0aad-41ed-83f4-97be242c8f20 bd3b718a-0680-4d9d-8ab2-e1d2b4ac806d 1

# Enable important wake timers only when the computer is plugged-in
powercfg /SETACVALUEINDEX SCHEME_CURRENT 238c9fa8-0aad-41ed-83f4-97be242c8f20 bd3b718a-0680-4d9d-8ab2-e1d2b4ac806d 2
```

### Battery

```bash
# Disable wake timers when the computer is on battery
powercfg /SETDCVALUEINDEX SCHEME_CURRENT 238c9fa8-0aad-41ed-83f4-97be242c8f20 bd3b718a-0680-4d9d-8ab2-e1d2b4ac806d 0

# Enable wake timers when the computer is on battery
powercfg /SETDCVALUEINDEX SCHEME_CURRENT 238c9fa8-0aad-41ed-83f4-97be242c8f20 bd3b718a-0680-4d9d-8ab2-e1d2b4ac806d 1

# Enable important wake timers only when the computer on battery
powercfg /SETDCVALUEINDEX SCHEME_CURRENT 238c9fa8-0aad-41ed-83f4-97be242c8f20 bd3b718a-0680-4d9d-8ab2-e1d2b4ac806d 2
```