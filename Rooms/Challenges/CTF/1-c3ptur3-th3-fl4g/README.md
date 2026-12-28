# TryHackMe: c4ptur3-th3-fl4g

| Field | Value |
|---|---|
| Room | https://tryhackme.com/room/c4ptur3th3fl4g |
| Difficulty | Easy (about 45 minutes) |
| Topics | Encoding, ciphers, spectrograms, steganography, file analysis |
| Platform used | Linux (Kali or Ubuntu) |

> Spoiler policy: this writeup teaches the method. Run the commands yourself to obtain the answers.

## 1. Learning objectives

- Tell apart **encoding**, **encryption** and **hashing**.
- Recognise common formats by sight.
- Find data hidden in audio, images and appended archives.

```
Encoding    reversible, no key      (Base64, hex, binary)
Encryption  reversible, needs a key (AES, RSA)
Hashing     one-way                 (SHA-256)
```

ROT13 and ROT47 are technically ciphers, but their "key" is public, so they protect nothing.

## 2. Setup

```bash
sudo apt update
sudo apt install -y python3 xxd steghide binwalk libimage-exiftool-perl unrar sox audacity
```

| Tool | Why it is used |
|---|---|
| `base64`, `base32` | Built into coreutils; `-d` decodes |
| `xxd` | Converts between bytes and hex |
| `tr` | Swaps one character set for another, ideal for rotation ciphers |
| `python3` | Handles formats the shell has no native decoder for |
| `exiftool` | Reads file metadata |
| `strings` | Prints readable text inside binary files |
| `binwalk` | Detects files embedded inside other files |
| `steghide` | Extracts data hidden in JPEG, BMP, WAV and AU files |
| `sox`, Audacity | Draw audio spectrograms |

## 3. Task 1: Translation and shifting

### Identification cheat sheet

| Clue | Likely format |
|---|---|
| Letters replaced by look-alike digits | Leetspeak |
| Only 0 and 1, in groups of 8 | Binary (ASCII) |
| A-Z and 2-7, `=` padding | Base32 |
| Mixed case, digits, `+` `/`, `=` padding | Base64 |
| Pairs of 0-9 and a-f | Hexadecimal |
| Word shapes intact, letters scrambled | ROT13 / Caesar |
| Dense punctuation and letters | ROT47 |
| Dots and dashes | Morse |
| Numbers from 32 to 126 | ASCII decimal |

### 1.1 Leetspeak

`c4n y0u c4p7u23 7h3 f149?`

No tool is needed: read the digits as letters (4=a, 0=o, 7=t, 3=e). Context matters, since `2` and `9` stand for different letters than you might first guess. Read the whole sentence.

### 1.2 Binary

Each group of 8 bits is one ASCII character. `int(x, 2)` reads the group as base 2 and `chr()` turns the number into a character.

```bash
python3 -c 'print("".join(chr(int(b,2)) for b in input().split()))'
```

Run it, then paste the binary string.

### 1.3 Base32

```bash
echo 'MJQXGZJTGIQGS4ZAON2XAZLSEBRW63LNN5XCA2LOEBBVIRRHOM======' | base32 -d
```

Base32 stores 5 bits per character. Its single-case alphabet survives case-insensitive systems, which is why TOTP secrets use it.

### 1.4 Base64

```bash
echo 'RWFjaCBCYXNlNjQgZGlnaXQgcmVwcmVzZW50cyBleGFjdGx5IDYgYml0cyBvZiBkYXRhLg==' | base64 -d
```

Base64 stores 6 bits per character, so 3 bytes become 4 characters. You will meet it in email attachments, HTTP Basic authentication and JWTs (URL-safe variant).

### 1.5 Hexadecimal

```bash
echo '68 65 78 61 64 65 63 69 6d 61 6c 20 6f 72 20 62 61 73 65 31 36 3f' | xxd -r -p
```

`-r` reverses (hex to bytes) and `-p` accepts plain hex without offsets. One byte is exactly two hex digits.

### 1.6 ROT13

```bash
echo 'Ebgngr zr 13 cynprf!' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

Each letter moves 13 places. The alphabet has 26 letters, so the same command encodes and decodes.

### 1.7 ROT47

```bash
echo '*@F DA:? >6 C:89E C@F?5 323J C:89E C@F?5 Wcf E:>6DX' | tr '!-~' 'P-~!-O'
```

ROT47 rotates all 94 printable ASCII characters (`!` to `~`), so digits and symbols change too.

### 1.8 Morse

```bash
python3 - << 'PY'
codes = ".- -... -.-. -.. . ..-. --. .... .. .--- -.- .-.. -- -. --- .--. --.- .-. ... - ..- ...- .-- -..- -.-- --..".split()
table = dict(zip(codes, "ABCDEFGHIJKLMNOPQRSTUVWXYZ"))
msg = "- . .-.. . -.-. --- -- -- ..- -. .. -.-. .- - .. --- -. / . -. -.-. --- -.. .. -. --."
print(" ".join("".join(table[c] for c in w.split()) for w in msg.split(" / ")))
PY
```

The `/` marks the word break (the line break in the room).

### 1.9 ASCII decimal

```bash
python3 -c 'print("".join(map(chr, map(int, "85 110 112 97 99 107 32 116 104 105 115 32 66 67 68".split()))))'
```

### 1.10 Layered encoding

The last string begins with `LS0tLS0`, which is Base64 for `-----`, the Morse digit 0. Decoding reveals further layers. Peel one at a time and identify each output with the cheat sheet.

Copy the whole string from the room into `layers.txt`, then save this as `peel.py`:

```python
import base64, re

MORSE = {"-----": "0", ".----": "1"}

def rot47(s):
    return "".join(chr(33 + (ord(c) - 33 + 47) % 94) if 33 <= ord(c) <= 126 else c for c in s)

def peel(s):
    t = s.split()
    if all(x in MORSE for x in t):
        return "Morse", "".join(MORSE[x] for x in t)
    if re.fullmatch(r"[01\s]+", s):
        bits = "".join(t)
        return "Binary", "".join(chr(int(bits[i:i+8], 2)) for i in range(0, len(bits), 8))
    if all(x.isdigit() for x in t):
        return "Decimal", "".join(chr(int(x)) for x in t)
    r = rot47(s)
    if all(x.isdigit() for x in r.split()):
        return "ROT47", r
    if len(t) == 1 and re.fullmatch(r"[A-Za-z0-9+/]+={0,2}", s):
        return "Base64", base64.b64decode(s).decode()
    return None, s

data = open("layers.txt").read().strip()
while True:
    name, data = peel(data)
    if name is None:
        break
    print(f"[{name}] {data[:60]}")
print("\nResult:", data)
```

```bash
python3 peel.py
```

It prints each layer as it removes it, so you can follow the chain.

## 4. Task 2: Spectrograms

A spectrogram plots time (x), frequency (y) and loudness (colour). Sound can be crafted so that its frequencies draw text, which you cannot hear but can see.

```bash
sox secret.wav -n spectrogram -o spec.png
```

`-n` means no audio output; only the image is produced. Replace `secret.wav` with the downloaded file's name.

In Audacity: open the file, click the track name menu, choose **Spectrogram**, then zoom in. If text is cut off, raise the maximum frequency in the spectrogram settings.

## 5. Task 3: Steganography

Encryption hides the meaning of a message; steganography hides that a message exists. Investigate from cheapest check to most specific:

```bash
file image.jpg          # real type, regardless of extension
exiftool image.jpg      # comments and metadata
strings -n 8 image.jpg  # readable text of 8+ characters
steghide info image.jpg # is something embedded?
steghide extract -sf image.jpg
```

`-sf` names the stego file. When asked for a passphrase, try pressing Enter first (empty passphrase). Read the extracted file with `cat`.

## 6. Task 4: Security through obscurity

Hiding a file inside another is not protection: anyone who inspects the bytes can find it.

```
+------------------+---------------------------+
|  image data      |  appended archive         |
+------------------+---------------------------+
   viewer shows       viewer ignores this,
   this part          binwalk finds it
```

```bash
binwalk file.jpg      # list embedded signatures and offsets
binwalk -e file.jpg   # extract them into _file.jpg.extracted/
unrar x file.jpg      # alternative if binwalk reports a RAR archive
```

The first filename listed inside the archive answers question 1. Then inspect the extracted file:

```bash
strings -n 8 <extracted_file> | tail -n 20
```

Hidden text is often appended at the end, hence `tail`.

## 7. Defensive takeaways

| Lesson | Defender's action |
|---|---|
| Encoding is not secrecy | Never "protect" credentials with Base64; hash passwords, encrypt secrets |
| Attackers layer encodings | Decode recursively when analysing suspicious scripts and logs |
| Files can carry hidden payloads | Check content type and appended data on uploads, not only extensions |
| Obscurity fails | Rely on keys and access control, not secret hiding places |

<div align="center">

**Learn. Practice. Document.**

*ZIAD Z.*

</div>