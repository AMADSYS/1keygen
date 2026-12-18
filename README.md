# 1keygen

**One sentence. Every key.**

Remember one sentence. Get any password, PIN or recovery key back, on any device, whenever you need it.

- Use it online: **https://1keygen.com**
- Use it offline: download `1keygen.html` from [Releases](../../releases/latest) and open it in any browser. It needs no internet and no installation.

> Status: release candidate, under review. Not yet a public release.

## What it does

1. **Type your sentence.** A small private memory, in your own language. It never leaves your device.
2. **Add the keys you need.** A password, a PIN, a phone pattern, a vault key or a disk recovery key. Name each one after the thing it is for. The same sentence and the same name always make the same key.
3. **Export one QR code.** It holds your list of names and any recovery codes you were given, locked with your sentence. Print it or keep the file. Next time, scan it and type your sentence.

Optionally, three pictures (who, what, where) can be added beside the sentence.

Watch: [why, in 30 seconds](https://youtu.be/kryPEdVxllM) · [how to use it, 90 seconds](https://youtu.be/zTbV_lZKSP8) · بالعربية: [لماذا](https://youtu.be/rjNbuodY6LQ) · [طريقة الاستخدام](https://youtu.be/Ght8i09CTr8)

## What to know before you start

- If you forget your sentence, every key made from it is lost. Nobody can recover it, including us.
- Anyone who learns your sentence can make all your keys. Never type it into a chat, an email or a note.
- Use a different sentence for disks than for passwords.

## Privacy

The tool sends nothing. It has no account, no cookies and no tracking script. Your sentence and your keys are never stored; only the keys you were given are kept, locked, inside the QR code you export.

## Check your copy

Each release lists the SHA-256 fingerprint of `1keygen.html`. Compute the fingerprint of the file you downloaded and compare:

- Windows (PowerShell): `Get-FileHash 1keygen.html -Algorithm SHA256`
- macOS: `shasum -a 256 1keygen.html`
- Linux: `sha256sum 1keygen.html`

Inside the tool, the menu has "Check this copy": it makes 12 public test keys and compares them.

## Languages

English and Arabic are written by AMADSYS. The other 17 languages (Español, Português, Français, Deutsch, Nederlands, Italiano, Türkçe, Русский, Bahasa Indonesia, Tiếng Việt, ไทย, हिन्दी, اردو, 日本語, 简体中文, 繁體中文, 한국어) were translated by AI and may need adjustment in places. If something reads wrong in your language, the [translations](translations) folder has one side-by-side file per language, with the English beside it, and a short guide for sending a correction. You can always switch the tool to English from its language menu.

## Feedback

Ideas, problems and wording corrections are welcome in [Issues](../../issues). Please never include a real sentence, key or exported code in an issue.

To report a security weakness privately, see [SECURITY.md](SECURITY.md).

## What is in this repository

The offline tool (under Releases), this description and the translation files. The source code is not published here.

## Licence

1keygen is free to use. See [LICENSE.md](LICENSE.md).

A public tool by **AMADSYS**.
