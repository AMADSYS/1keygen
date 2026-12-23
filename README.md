# 1keygen

**One sentence generates every key!**

Remember one sentence. Get your passwords, PINs and BitLocker keys back, on any device, whenever you need them.

- Use it online: **https://1keygen.com**
- Use it offline: download `1keygen.html` from [Releases](../../releases/latest) and open it in any browser. It needs no internet and no installation.

> **Status: public release candidate.** Please try it and tell us what you think: **info@amadsys.com**
>
> The way keys are made may still change before version 1.0. Don't rely on it for important keys yet.

## How to use it

1. **Type your sentence.** A small private memory, in your own language. It never leaves your device.
2. **Add keys.** Generate a password, a PIN, a phone pattern or a BitLocker key, or store a key you were given, such as your recovery codes. The same sentence, name and key number always make the same key.
3. **Export your keys.** One QR code or file holds them all, locked with your sentence. Print it or keep it somewhere safe. If you only generate keys, you can skip this step and remember your sentence, names and key numbers instead.

You can also add three pictures (who, what, where) beside the sentence.

## Watch

| | English | العربية |
|---|---|---|
| Why 1keygen (35 seconds) | [Watch](https://youtu.be/NyW1_RV_8LM) | [شاهد](https://youtu.be/dfBHxQ11cAM) |
| How to use it (85 seconds) | [Watch](https://youtu.be/jS8h8FQ4WoU) | [شاهد](https://youtu.be/EkAiJxPrJd4) |

## What to know before you start

- If you forget your sentence, every key made from it is lost. Nobody can recover it, including us.
- Anyone who learns your sentence can make your keys. Never type it into a chat, an email or a note.
- A stored key lives only in your exported QR code or file. Export again after every change.

## Privacy

The tool sends nothing. It has no account, no cookies and no tracking script. It never stores your sentence. Your exported QR code or file is locked with your sentence.

## Check your copy

Each release lists the SHA-256 fingerprint of `1keygen.html`. Compute the fingerprint of the file you downloaded and compare:

- Windows (PowerShell): `Get-FileHash 1keygen.html -Algorithm SHA256`
- macOS: `shasum -a 256 1keygen.html`
- Linux: `sha256sum 1keygen.html`

In the tool, open **About** and choose **Check this copy**: it makes the 14 public test keys and compares them.

## Languages

AMADSYS writes the English and Arabic. The other 17 languages (Español, Português, Français, Deutsch, Nederlands, Italiano, Türkçe, Русский, Bahasa Indonesia, Tiếng Việt, ไทย, हिन्दी, اردو, 日本語, 简体中文, 繁體中文, 한국어) were translated by AI and may need corrections. The [translations](translations) folder has one side-by-side file per language and a short guide for sending a correction.

## Send us your feedback

**Write to [info@amadsys.com](mailto:info@amadsys.com)**, in English or Arabic. Ideas, problems and wording corrections are all welcome.

If something doesn't work, please tell us:

- the device and browser you used;
- the language of the tool;
- what you did, and what you expected to happen.

**Never send a real sentence, key or exported QR code.** We will never ask you for one.

For a security weakness, see [SECURITY.md](SECURITY.md). If you prefer GitHub, you can also open an [issue](../../issues).

## What is in this repository

This description and the translation files. The offline tool is under [Releases](../../releases). The source code is not published here yet.

## Licence

1keygen is free to use. See [LICENSE.md](LICENSE.md).

A public tool by **AMADSYS**.
