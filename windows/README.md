Layout for Windows (MSKLC)

## Install on Windows

1. Enable **.NET Framework 3.5** (Win+R → `optionalfeatures`).
2. Install **Microsoft Keyboard Layout Creator 1.4** (MSKLC).
3. In MSKLC: **File → Load Source File** → `windows/DvorakIT.klc`.
4. **Project → Build DLL and Setup Package**. Ignore warnings, not errors.
5. Run `setup.exe` from the folder MSKLC created.
6. **Settings → Time & language → Language & region →** your language **→ Language options → Add a keyboard → Dvorak - Qwerty ⌘ IT**.
7. **Restart Windows.** Without a restart the old version may stay in memory.

### Smart App Control

On Windows 11, **Smart App Control** can block `setup.exe` because MSKLC does not sign it. Microsoft's FAQ says there is no per-app exception: you can only turn Smart App Control off. This is your decision; I do not recommend turning off a security feature without understanding the trade-off. The `.klc` file is plain text you can read yourself.

## Known limits

- Tested on Windows 11 with MSKLC 1.4. On Windows 10/11, MSKLC may have trouble with custom dead keys; if so, try [KbdEdit](https://kbdedit.com/), which can import `.klc` files.
- The taskbar shows the language code (e.g. ITA), not the layout name. Windows decides this, not the layout.
- On a laptop without AltGr, use **Ctrl+Alt**.
- The key next to Z on ISO keyboards gives `§` and `±`, as on the Mac.
- Numeric keypad: not touched.
- The Caps Lock layer follows the standard Windows rule, not every Mac detail.
