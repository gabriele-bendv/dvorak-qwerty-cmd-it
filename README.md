# Dvorak - Qwerty ⌘ IT

A Dvorak keyboard layout with **Qwerty shortcuts** (Ctrl+C, V, X, Z… stay where they are on a Qwerty keyboard, like ⌘ on the Mac "Dvorak - Qwerty ⌘" layout) and **Italian accents on a dead key**.

- **Windows**: `windows/DvorakIT.klc`, to build with Microsoft Keyboard Layout Creator (MSKLC). Tested on Windows 11.
- **macOS**: coming soon (in testing).

> 🇮🇹 Versione italiana più sotto / Italian version below.

## Italian accents

Press the dead key `'` (the key where Dvorak has `'`, i.e. the Qwerty `Q` position), then:

| After `'` | Lowercase | Uppercase (hold Shift on the second key) |
|---|---|---|
| `'` | á | Á |
| `,` | ó | Ó |
| `.` | é | É |
| `p` | ú | Ú |
| `y` | í | Í |
| `a` `e` `i` `o` `u` | à è ì ò ù | À È Ì Ò Ù |
| Space | `'` | |

Example: `'` then Shift+`e` gives È.

The real apostrophe is on the key where Dvorak has `;` (Qwerty `Z` position). Shift gives `:`, and `;` is on AltGr + the same key.

## What's in the layout

- **Base, Shift**: standard US Dvorak, with the changes above.
- **Ctrl**: Ctrl+letter shortcuts are on the Qwerty positions, thanks to the virtual-key codes in the `.klc` file.
- **AltGr (Ctrl+Alt) layer**: å ø æ œ ç ß, € £ ¥ ¢, typographic quotes and dashes, and common symbols (° • ¶ § ª º ¡ ¿ « » © ® ™ µ ÷ ±).
- **Dead keys on AltGr**: acute ´ (AltGr + the Dvorak `e` key), diaeresis ¨ (`u`), circumflex ^ (`i`), tilde ~ (`n`), grave `` ` `` (the `` ` `` key).
- Math symbols and rarely used accents from the Mac layout were left out on Windows.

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

## Related projects

- [adobe-type-tools/keyboard-layouts](https://github.com/adobe-type-tools/keyboard-layouts): script that converts Mac `.keylayout` to `.klc`.
- [Kalamine](https://pypi.org/project/kalamine): keyboard layout generator for Windows, macOS and Linux.

## License

MIT, © 2026 BenDV. See `LICENSE`.

---

# 🇮🇹 Italiano

Layout **Dvorak** con **scorciatoie Qwerty** (Ctrl+C, V, X, Z… restano dove sono sulla Qwerty, come ⌘ sul layout Mac "Dvorak - Qwerty ⌘") e **accenti italiani su tasto morto**.

- **Windows**: `windows/DvorakIT.klc`, da costruire con Microsoft Keyboard Layout Creator (MSKLC). Provato su Windows 11.
- **macOS**: in arrivo (in fase di test).

## Accenti italiani

Premi il tasto morto `'` (il tasto dove il Dvorak ha `'`, cioè la posizione Qwerty `Q`), poi:

| Dopo `'` | Minuscola | Maiuscola (Maiusc sulla seconda lettera) |
|---|---|---|
| `'` | á | Á |
| `,` | ó | Ó |
| `.` | é | É |
| `p` | ú | Ú |
| `y` | í | Í |
| `a` `e` `i` `o` `u` | à è ì ò ù | À È Ì Ò Ù |
| Spazio | `'` | |

Esempio: `'` poi Maiusc+`e` dà È.

L'apostrofo vero è sul tasto dove il Dvorak ha `;` (posizione Qwerty `Z`). Con Maiusc dà `:`, e `;` è su AltGr + lo stesso tasto.

## Installazione su Windows

1. Attiva **.NET Framework 3.5** (Win+R → `optionalfeatures`).
2. Installa **Microsoft Keyboard Layout Creator 1.4** (MSKLC).
3. In MSKLC: **File → Load Source File** → `windows/DvorakIT.klc`.
4. **Project → Build DLL and Setup Package**. Ignora gli avvisi, non gli errori.
5. Esegui `setup.exe` dalla cartella creata da MSKLC.
6. **Impostazioni → Ora e lingua → Lingua e area geografica →** Italiano **→ Opzioni lingua → Aggiungi una tastiera → Dvorak - Qwerty ⌘ IT**.
7. **Riavvia Windows.** Senza riavvio può restare in memoria la versione precedente.

### Controllo intelligente delle app

Su Windows 11 **Smart App Control** (Controllo intelligente delle app) può bloccare `setup.exe`, perché MSKLC non lo firma. Secondo la FAQ di Microsoft non esistono eccezioni per singola app: si può solo spegnerlo. La scelta è tua; il file `.klc` è un testo che puoi leggere.

## Limiti noti

- Provato su Windows 11 con MSKLC 1.4. Su Windows 10/11 MSKLC può avere problemi con i tasti morti personalizzati: in tal caso prova [KbdEdit](https://kbdedit.com/), che importa i file `.klc`.
- La barra di Windows mostra il codice della lingua (es. ITA), non il nome del layout.
- Su un portatile senza AltGr usa **Ctrl+Alt**.
- Il tasto accanto alla Z sulle tastiere ISO dà `§` e `±`, come sul Mac.
- Tastierino numerico: non modificato.
- Il livello Blocco Maiusc segue la regola standard di Windows.

## Licenza

MIT, © 2026 BenDV. Vedi `LICENSE`.
