<div align="center">

# Day 17 — Digital Forensics

<p align="center">
  <img src="screenshots/pic1.jpg" alt="Day 17 — Unwrap the Evidence Completion Screen" width="700"/>
</p>


### File Recovery, Metadata Analysis & Hidden Data Extraction

[![Event](https://img.shields.io/badge/Event-Advent_of_Cyber_2026-red?style=flat-square)](https://tryhackme.com/)
[![Category](https://img.shields.io/badge/Category-Digital_Forensics-blue?style=flat-square)](https://tryhackme.com/)
[![Focus](https://img.shields.io/badge/Focus-File_Analysis_&_Recovery-green?style=flat-square)](https://tryhackme.com/)
[![Platform](https://img.shields.io/badge/Platform-Linux-black?style=flat-square)](https://www.kernel.org/)

**Learn. Practice. Document.**

</div>

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. Understanding File Signatures](#2-understanding-file-signatures)
  - [2.1 How Computers Identify Files](#21-how-computers-identify-files)
  - [2.2 Common Magic Bytes](#22-common-magic-bytes)
  - [2.3 File Identification with `file`](#23-file-identification-with-file)
  - [2.4 Inspecting Bytes with `xxd`](#24-inspecting-bytes-with-xxd)
- [3. Repairing Corrupted Files](#3-repairing-corrupted-files)
  - [3.1 Understanding File Corruption](#31-understanding-file-corruption)
  - [3.2 Using a Hex Editor](#32-using-a-hex-editor)
  - [3.3 Practical File Recovery](#33-practical-file-recovery)
- [4. Extracting File Metadata](#4-extracting-file-metadata)
  - [4.1 What Is Metadata?](#41-what-is-metadata)
  - [4.2 Understanding EXIF](#42-understanding-exif)
  - [4.3 Using ExifTool](#43-using-exiftool)
  - [4.4 Extracting GPS Coordinates](#44-extracting-gps-coordinates)
- [5. Discovering Hidden Data](#5-discovering-hidden-data)
  - [5.1 Searching with `strings`](#51-searching-with-strings)
  - [5.2 Identifying Embedded Files with Binwalk](#52-identifying-embedded-files-with-binwalk)
  - [5.3 Extracting Hidden Archives](#53-extracting-hidden-archives)
  - [5.4 Understanding Password-Protected Archives](#54-understanding-password-protected-archives)
- [6. Practical Investigation Workflow](#6-practical-investigation-workflow)
- [7. Important Tools and Commands](#7-important-tools-and-commands)
- [8. Digital Forensics Best Practices](#8-digital-forensics-best-practices)
- [9. Key Concepts and Takeaways](#9-key-concepts-and-takeaways)
- [10. Investigation Findings](#10-investigation-findings)
- [11. Screenshots](#11-screenshots)
- [12. Conclusion](#12-conclusion)
- [13. References](#13-references)

---

# 1. Overview

Day 17 focuses on **Digital Forensics** and the techniques used to recover, inspect, and extract information from suspicious digital files.

During McSkidy's investigation of the GET Bandits' activities in Wareville, she recovers a damaged file from a compromised machine connected to the power grid.

The file appears unreadable, but its contents may still be intact. The challenge is to recover the file, examine the information it contains, and uncover data the attackers attempted to hide.

Through this investigation, I explored several fundamental digital forensic techniques:

- Identifying files through their internal signatures.
- Inspecting hexadecimal data.
- Repairing corrupted file headers.
- Extracting metadata from images.
- Identifying geographic information through EXIF GPS data.
- Searching files for readable hidden information.
- Detecting and extracting embedded archives.

### Learning Objectives

By completing this room, I learned how to:

- Understand how computers identify file types.
- Recognize common file signatures and magic bytes.
- Inspect raw file contents using hexadecimal tools.
- Repair corrupted file signatures with a hex editor.
- Extract image metadata using ExifTool.
- Convert GPS information into map-ready coordinates.
- Search files for readable strings.
- Identify embedded files using Binwalk.
- Extract hidden archives from image files.

---

# 2. Understanding File Signatures

## 2.1 How Computers Identify Files

A computer does not necessarily determine a file's actual type from its name or extension.

For example:

```text
photo.jpg
```

The `.jpg` extension suggests that the file is a JPEG image, but anyone can rename a file and give it a different extension.

To identify a file more reliably, forensic tools inspect its internal structure.

One of the most important elements is the **file signature**, commonly called *magic bytes*.

Magic bytes are characteristic byte sequences found at specific positions in a file, often at the beginning.

They act like an identification marker that helps software recognize the file format.

### Example

Consider these filenames:

```text
document.pdf
photo.jpg
archive.zip
```

Changing their extensions does not change their underlying file formats.

A file renamed from:

```text
photo.jpg
```

to:

```text
photo.txt
```

is still a JPEG image if its internal structure has not changed.

**Key takeaway:** A file extension is a label; the internal file signature provides stronger evidence of the actual file type.

## 2.2 Common Magic Bytes

Different file formats use different signatures.

| File Type | Magic Bytes (Hexadecimal) | Readable Marker |
|---|---|---|
| JPEG | `FF D8 FF` | JFIF / Exif |
| PNG | `89 50 4E 47 0D 0A 1A 0A` | PNG |
| PDF | `25 50 44 46` | `%PDF` |
| ZIP | `50 4B 03 04` | `PK` |

The signatures above are common examples. Some formats have additional valid signatures depending on their structure.

### Why Magic Bytes Matter

When an attacker modifies the beginning of a file, the operating system or an application may no longer recognize its format.

For example, a valid PDF starts with:

```text
25 50 44 46
```

These bytes represent:

```text
%PDF
```

If the first byte is replaced with `00`, the signature becomes:

```text
00 50 44 46
```

The file may no longer be recognized as a PDF even if much of its original content is intact.

### Two Ways to Identify a Damaged File

**Method 1 — Surviving Magic Bytes**

If some bytes of the original signature remain, compare them with known file signatures.

**Method 2 — Readable Markers**

If the complete signature has been damaged, inspect readable text and other file structures that remain inside the file.

For example:

- `JFIF` may indicate JPEG-related data.
- `%PDF` may indicate a PDF document.
- `PNG` may indicate a PNG image.

These markers are useful clues, but they should be validated with file-format analysis rather than treated as definitive proof by themselves.

---

## 2.3 File Identification with `file`

The Linux `file` command examines a file's contents and attempts to identify its format.

It does not simply trust the file extension.

### Basic Syntax

```bash
file <filename>
```

Example:

```bash
file suspect_file
```

Possible output:

```text
suspect_file: data
```

The result `data` means that the utility could not identify a recognized file format from the information it examined.

This can happen when:

- The file signature is damaged.
- The file contains an unsupported format.
- The file is encrypted or compressed.
- The file does not match a recognized signature.

After repairing a file, run the command again to verify whether it is recognized.

---

## 2.4 Inspecting Bytes with `xxd`

`xxd` is a command-line utility that displays file contents in hexadecimal form.

It is useful when examining:

- File signatures.
- Corrupted headers.
- Embedded information.
- Individual bytes.
- Raw file structures.

### Basic Syntax

```bash
xxd <filename>
```

To inspect only the beginning of a file:

```bash
xxd suspect_file | head -2
```

Alternatively, display only the first 32 bytes:

```bash
xxd -l 32 suspect_file
```

### Understanding the Output

Example:

```text
00000000: 0050 4446 2d31 2e37 0a25 c3a4 c3bc c3b6  .PDF-1.7.%......
00000010: c39f 0a32 2030 206f 626a 0a3c 3c2f 4c65  ...2 0 obj.<</Le
```

The output has three main parts:

| Part | Description |
|---|---|
| Offset | Position of the displayed bytes inside the file. |
| Hexadecimal | Numerical representation of the file's bytes. |
| ASCII | Readable representation of bytes when possible. |

In this example, the first byte is:

```text
00
```

The remaining bytes contain:

```text
50 44 46
```

These correspond to the readable marker:

```text
PDF
```

The original PDF signature should begin with:

```text
25 50 44 46
```

Therefore, the first byte is likely the damaged part of the signature.

---

# 3. Repairing Corrupted Files

## 3.1 Understanding File Corruption

A corrupted file is a file whose contents or structure have been damaged or modified.

In this challenge, the damage focuses on the file header, especially its magic bytes.

When the signature is damaged, software may fail to recognize the file.

However, the rest of the file may still contain valid information.

### Common Causes of File Corruption

- Accidental modification of file contents.
- Incomplete file transfers.
- Storage or hardware failures.
- Interrupted write operations.
- Deliberate modification by an attacker.

The challenge demonstrates intentional corruption as a way of making digital evidence appear unusable.

### Forensic Objective

The investigator must:

1. Identify the actual file format.
2. Determine which bytes are damaged.
3. Recover the correct signature.
4. Repair the file structure where possible.
5. Verify that the recovered file can be opened.

## 3.2 Using a Hex Editor

A **hex editor** allows an investigator to view and modify individual bytes in a file.

Unlike a normal text editor, it works directly with the hexadecimal representation of data.

The challenge uses:

```text
hexedit
```

### Opening a File

```bash
hexedit suspect_file
```

### Basic Hexedit Controls

| Action | Key |
|---|---|
| Move between bytes | Arrow keys |
| Modify a byte | Type the hexadecimal value |
| Save and exit | `Ctrl + X`, then `Y` |
| Exit without saving | `Ctrl + C` |

### Example: Repairing a PDF Signature

Original signature:

```text
25 50 44 46
```

Corrupted signature:

```text
00 50 44 46
```

The first byte should be restored from:

```text
00
```

to:

```text
25
```

After restoring the byte, save the modified file.

### Confirming the Repair

Run:

```bash
file suspect_file
```

Expected result:

```text
suspect_file: PDF document, version 1.7
```

The system now recognizes the file as a PDF document.

**Important:** Restoring magic bytes repairs the file identification header. It does not guarantee that every other part of the file is intact.

## 3.3 Practical File Recovery

The actual evidence in the challenge is located on the Desktop.

Move into the directory:

```bash
cd ~/Desktop
```

List the available files:

```bash
ls
```

The recovered evidence is:

```text
grid_dump
```

### Investigation Procedure

First, identify the file:

```bash
file grid_dump
```

Then inspect its first bytes:

```bash
xxd grid_dump | head -2
```

In this exercise, the complete signature at the beginning has been removed.

Therefore, inspect the readable information on the right side of the `xxd` output.

Use the remaining readable markers to identify the original format and determine the complete signature that must be restored.

### Preserve the Original Evidence

For professional forensic practice, create a working copy before modifying the original:

```bash
cp grid_dump grid_dump.repaired
```

Open the copy:

```bash
hexedit grid_dump.repaired
```

Restore the correct bytes according to the identified file format, save the file, and verify it:

```bash
file grid_dump.repaired
```

Once the format has been confirmed, open the recovered file with an appropriate viewer.

The objective is to inspect the recovered image for additional clues.

---

# 4. Extracting File Metadata

## 4.1 What Is Metadata?

**Metadata** means data about data.

It is information that describes a file rather than simply representing its visible contents.

Depending on the file type, metadata can contain:

- Creation or modification information.
- Device information.
- Software information.
- File dimensions.
- Author information.
- Location information.
- Technical properties.

Metadata can be particularly valuable during digital forensic investigations because it may provide additional context about when, where, or how a file was created.

## 4.2 Understanding EXIF

**EXIF (Exchangeable Image File Format)** is a standard used to store metadata in image files, particularly photographs.

Digital cameras and smartphones can automatically record information when capturing an image.

Depending on the device and its settings, EXIF metadata may contain:

- Date and time the photograph was captured.
- Camera manufacturer and model.
- Image dimensions.
- Exposure settings.
- GPS coordinates.
- Software used to edit the image.

### Example

A photograph may contain:

```text
Date/Time Original : 2021:08:04 14:12:09
GPS Position       : 40 deg 41' 21.12" N, 74 deg 2' 40.20" W
Image Size         : 800x600
```

This information can help an investigator establish a timeline and potentially identify where an image was captured.

**Important:** Metadata can be modified, removed, or deliberately falsified. It should be corroborated with other evidence.

## 4.3 Using ExifTool

**ExifTool** is a utility used to read, write, and edit metadata in many different file formats.

It is particularly useful for examining image metadata during digital forensic investigations.

### Display All Available Metadata

```bash
exiftool seized_photo.jpg
```

This displays the metadata that ExifTool can identify in the file.

Example output:

```text
ExifTool Version Number : 12.76
File Name              : seized_photo.jpg
File Size              : 60 kB
File Type              : JPEG
MIME Type              : image/jpeg
Date/Time Original     : 2021:08:04 14:12:09
GPS Position           : 40 deg 41' 21.12" N, 74 deg 2' 40.20" W
Image Size             : 800x600
```

### Extract Specific Metadata Fields

Instead of displaying everything, we can request only the fields relevant to an investigation.

```bash
exiftool -DateTimeOriginal -GPSPosition seized_photo.jpg
```

This retrieves:

- `DateTimeOriginal`: Original capture date and time.
- `GPSPosition`: Geographic position, when available.

### Why This Is Useful

Filtering the output makes it easier to focus on information relevant to an investigation.

For example, if the objective is to establish where and when a photograph was taken, these fields are more useful than unrelated camera settings.

## 4.4 Extracting GPS Coordinates

GPS metadata may contain latitude and longitude values.

These coordinates can help investigators identify a potential geographic location.

### Display Coordinates in Decimal Format

Use the `-c` option with the coordinate format:

```bash
exiftool -c "%.6f" -GPSPosition seized_photo.jpg
```

Example output:

```text
GPS Position : 40.689200 N, 74.044500 W
```

The coordinates are displayed in decimal degrees with six decimal places.

### Understanding Latitude and Longitude

GPS coordinates consist of two values:

| Coordinate | Description |
|---|---|
| Latitude | Identifies the north-south position. |
| Longitude | Identifies the east-west position. |

The cardinal directions determine the sign of each coordinate:

| Direction | Sign |
|---|---|
| North | Positive |
| South | Negative |
| East | Positive |
| West | Negative |

### Example Conversion

ExifTool output:

```text
40.689200 N, 74.044500 W
```

Map-ready coordinates:

```text
40.689200, -74.044500
```

The negative sign is required because the longitude is West.

### Mapping the Location

Coordinates can be entered into an online map service:

[Google Maps](https://www.google.com/maps)

Use the format:

```text
latitude, longitude
```

This allows the investigator to visualize the potential location associated with the photograph.

**Important:** GPS metadata may not be present, accurate, or trustworthy. Verify the location using independent evidence when possible.

---

# 5. Discovering Hidden Data

## 5.1 Searching with `strings`

Files contain bytes, but some of those bytes can represent readable text.

The Linux `strings` command scans a file and extracts sequences of printable characters.

It is useful for discovering:

- Embedded text.
- Filenames.
- Messages.
- Application identifiers.
- Potentially hidden information.
- References to additional files.

### Basic Syntax

```bash
strings <filename>
```

Example:

```bash
strings captured_image.jpg
```

Illustrative output:

```text
JFIF
Exif
[... additional strings ...]
secret_note.txt
secret_note.txt
REDACTED SECRET NOTE
```

### Interpreting the Output

Most of the output may be unrelated to the investigation.

However, the appearance of:

```text
secret_note.txt
```

is worth investigating.

A filename found inside an image may indicate that additional file data has been appended or embedded.

However, `strings` alone does not prove that a complete hidden file exists.

Further examination is required.

### Useful Command

```bash
strings captured_image.jpg | less
```

This allows the investigator to review the extracted strings page by page.

To search for a particular keyword:

```bash
strings captured_image.jpg | grep -i "secret"
```

---

## 5.2 Identifying Embedded Files with Binwalk

**Binwalk** is a firmware and file-analysis utility that identifies embedded file signatures and data structures inside a larger binary file.

It is useful for examining files that may contain additional hidden data.

### Basic Syntax

```bash
binwalk <filename>
```

Example:

```bash
binwalk captured_image.jpg
```

Illustrative output:

```text
DECIMAL       HEXADECIMAL     DESCRIPTION
----------------------------------------------------------
0             0x0             JPEG image data, JFIF standard 1.01
12            0xC             TIFF image data, little-endian
54321         0xD431          Zip archive data, name: secret_note.txt
```

### Understanding the Results

| Field | Description |
|---|---|
| DECIMAL | Position of the identified data in decimal. |
| HEXADECIMAL | Position of the identified data in hexadecimal. |
| DESCRIPTION | Identified file format or signature. |

The example indicates:

- A JPEG image begins at offset `0`.
- TIFF-related image data appears within the image structure.
- A ZIP archive signature is detected at offset `54321`.

The ZIP archive is the important finding.

It suggests that another file is embedded within or appended to the JPEG.

**Important:** Binwalk identifies signatures and potential embedded structures. Its results should be examined to distinguish actual embedded files from ordinary file components or false positives.

### Automatic Extraction

Binwalk supports automatic extraction with:

```bash
binwalk -e captured_image.jpg
```

This attempts to extract recognized embedded files into an output directory.

Review the extracted files and validate their contents before treating them as evidence.

---

## 5.3 Extracting Hidden Archives

A ZIP archive can be appended to an image without necessarily preventing the image from opening.

This can create a file that appears to be an ordinary photograph while containing additional data.

If Binwalk identifies an embedded ZIP archive, the `unzip` utility may be able to process it.

### Inspecting the Archive

```bash
unzip -l captured_image.jpg
```

This lists the archive contents when the ZIP structure can be recognized.

### Extracting the Hidden File

```bash
unzip captured_image.jpg
```

Example:

```text
Archive:  captured_image.jpg
warning [captured_image.jpg]: 54321 extra bytes at beginning or within zipfile
(attempting to process anyway)
 extracting: secret_note.txt
```

### Understanding the Warning

The warning about extra bytes indicates that the ZIP archive is not necessarily located at the beginning of the file.

The original image data exists before the archive data.

This is consistent with a file containing more than one format.

The extracted file may now be inspected separately.

For example:

```bash
file secret_note.txt
```

Then:

```bash
cat secret_note.txt
```

Use an appropriate viewer or analysis tool depending on the actual file type.

---

## 5.4 Understanding Password-Protected Archives

An embedded ZIP archive may be protected by a password.

In that case, the archive can be identified, but its contents cannot be extracted without valid authentication.

The challenge indicates that the password may be hidden elsewhere in the recovered evidence.

### Important Investigation Steps

1. Identify the embedded archive with Binwalk.
2. Determine whether the archive is encrypted.
3. Search surrounding evidence for relevant clues.
4. Identify any candidate password from verified evidence.
5. Extract the archive using the recovered password.
6. Preserve and analyze the extracted contents.

The `unzip` utility can prompt for a password when an encrypted archive is encountered.

An alternative supported syntax is:

```bash
unzip -P <password> <archive>
```

However, supplying passwords directly in command-line arguments may expose them through shell history or process information.

Prefer an interactive password prompt where possible.

**Forensic principle:** Do not assume that an archive is empty or unusable just because it cannot be extracted immediately.

---

# 6. Practical Investigation Workflow

The final investigation brings together all the techniques covered in the challenge.

The evidence consists of a recovered file named:

```text
grid_dump
```

It was found on the Desktop of the practice machine.

The objective is to repair it, identify its metadata, and discover any concealed information.

## Phase 1 — Locate the Evidence

Move into the Desktop directory:

```bash
cd ~/Desktop
```

List available files:

```bash
ls
```

Identify the recovered evidence:

```text
grid_dump
```

## Phase 2 — Identify the File Format

```bash
file grid_dump
```

The output helps determine whether the system recognizes the file.

Inspect its initial bytes:

```bash
xxd grid_dump | head -2
```

Use any remaining readable markers to identify the original file format.

## Phase 3 — Repair the File

Create a working copy:

```bash
cp grid_dump grid_dump
```

Open the copy in the hex editor:

```bash
hexedit grid_dump
```

Restore the correct complete file signature based on the identified format.

Save the changes and confirm the result:

```bash
file grid_dump
```

Open the recovered image using an appropriate viewer.

## Phase 4 — Examine Image Metadata

Display metadata:

```bash
exiftool grid_dump
```

Extract the original capture time and GPS position:

```bash
exiftool -DateTimeOriginal -GPSPosition grid_dump
```

Display GPS coordinates in decimal form:

```bash
exiftool -c "%.6f" -GPSPosition grid_dump
```

Convert West or South coordinates to negative values when preparing them for map use.

Investigate the location using an online map service.

## Phase 5 — Search for Hidden Information

Extract readable strings:

```bash
strings grid_dump
```

Review the output for:

- Suspicious text.
- Filenames.
- Password clues.
- References to other files.

## Phase 6 — Identify Embedded Files

Scan the recovered image:

```bash
binwalk grid_dump
```

Inspect the results and identify any additional embedded file formats.

## Phase 7 — Extract Hidden Data

If a ZIP archive is identified, inspect it:

```bash
unzip -l grid_dump
```

Attempt extraction:

```bash
unzip grid_dump
```

If the archive is encrypted, investigate the surrounding evidence for the required password.

Finally, inspect and document the extracted contents.

### Investigation Workflow Summary

```text
        Locate Evidence
              |
              v
       Identify File Type
              |
              v
       Inspect Magic Bytes
              |
              v
        Repair Signature
              |
              v
       Verify Recovered File
              |
              v
       Extract Image Metadata
              |
              v
       Identify GPS Location
              |
              v
       Search with Strings
              |
              v
        Scan with Binwalk
              |
              v
      Extract Embedded Archive
              |
              v
       Analyze Hidden Evidence
```

---

# 7. Important Tools and Commands

| Tool | Purpose | Common Command |
|---|---|---|
| `file` | Identifies file types using internal signatures and other information. | `file filename` |
| `xxd` | Displays file contents in hexadecimal. | `xxd filename` |
| `hexedit` | Inspects and modifies individual bytes. | `hexedit filename` |
| `exiftool` | Reads and modifies metadata. | `exiftool filename` |
| `strings` | Extracts readable text from binary files. | `strings filename` |
| `binwalk` | Identifies embedded file signatures and structures. | `binwalk filename` |
| `unzip` | Lists and extracts ZIP archives. | `unzip filename` |
| `cp` | Creates a copy of a file. | `cp original copy` |
| `grep` | Searches text for specific patterns. | `grep "keyword" file` |
| `ls` | Lists directory contents. | `ls` |
| `less` | Displays file content page by page. | `less filename` |

---

# 8. Digital Forensics Best Practices

A forensic investigation should preserve the integrity of the original evidence.

The techniques used in this challenge modify and extract data, so it is important to work carefully.

### Evidence Preservation

- Preserve the original recovered file.
- Work on a separate copy when repairing or modifying evidence.
- Record the original filename and file size.
- Calculate a cryptographic hash before analysis.
- Record the tools and commands used.
- Keep extracted files organized and traceable.

### Useful Hashing Commands

Calculate a SHA-256 hash:

```bash
sha256sum grid_dump
```

Calculate the hash of the recovered copy:

```bash
sha256sum grid_dump.repaired
```

The hashes can be compared to identify whether the file contents changed.

A different hash after a repair is expected because the file has been modified.

### Metadata Reliability

Metadata can provide valuable clues, but it is not automatically trustworthy.

An investigator should consider:

- Whether the system clock was correct.
- Whether the metadata could have been modified.
- Whether the GPS location is plausible.
- Whether the timestamp includes timezone information.
- Whether independent evidence supports the conclusion.

### Safe Archive Extraction

- Inspect archive contents before extraction.
- Extract into a dedicated working directory.
- Avoid executing unknown files.
- Use appropriate scanning and analysis tools.
- Keep the original evidence unchanged.

---

# 9. Key Concepts and Takeaways

| Concept | Key Takeaway |
|---|---|
| Digital Forensics | Examining digital evidence to recover information and understand events. |
| File Signature | Identifies a file format using characteristic internal bytes. |
| Magic Bytes | Byte sequences commonly found at specific positions in file formats. |
| Hexadecimal | Base-16 representation used to inspect binary data. |
| File Corruption | Damage or modification that prevents normal file recognition or use. |
| `file` | Identifies file types through content-based inspection. |
| `xxd` | Displays raw bytes in hexadecimal and readable text. |
| `hexedit` | Allows byte-level file inspection and modification. |
| Metadata | Information describing a file. |
| EXIF | Standard for storing metadata in image files. |
| ExifTool | Utility for reading and modifying file metadata. |
| GPS Metadata | Geographic information that may reveal a photograph's location. |
| `strings` | Extracts readable character sequences from files. |
| Binwalk | Identifies embedded file signatures and structures. |
| ZIP Archive | Compressed archive that may contain additional files. |
| SHA-256 | Cryptographic hash function used to verify file integrity. |

### What I Learned

Through this challenge, I learned that a file's visible name and extension do not necessarily reveal its actual format.

By examining magic bytes and hexadecimal data, it is possible to identify damaged file signatures and recover files that appear unreadable.

I also explored how image metadata can reveal important information, including capture timestamps and geographic coordinates.

Finally, I learned how `strings` and Binwalk can help identify hidden information and embedded archives inside otherwise ordinary-looking files.

The main lesson is that digital evidence often contains more information than is immediately visible. A careful forensic investigation examines the file's structure, metadata, and hidden contents rather than relying only on what appears on the screen.

---

# 10. Investigation Findings

Record the actual results obtained from the lab.

| Investigation Item | Finding |
|---|---|
| Recovered filename | `grid_dump` |
| Original file type | `ADD_VERIFIED_FILE_TYPE` |
| Repaired file signature | `ADD_MAGIC_BYTES` |
| Original capture timestamp | `ADD_TIMESTAMP` |
| GPS coordinates | `ADD_COORDINATES` |
| Identified geographic location | `ADD_LOCATION` |
| Hidden archive type | `ADD_ARCHIVE_TYPE` |
| Embedded filename | `ADD_FILENAME` |
| Archive encryption status | `ADD_STATUS` |
| Final investigation result | `ADD_FINDING` |

*Only enter values verified from the recovered evidence.*

---

# 11. Screenshots

Screenshots documenting the file recovery, metadata analysis, and hidden-data investigation are stored in the `screenshots/` directory.

```text
DAY-17/
├── README.md
└── screenshots/
    ├── pic1.png
    └── ...
```


---

# 12. Conclusion

Day 17 provided a practical introduction to digital forensics and the techniques used to recover and investigate suspicious files.

Through McSkidy's investigation of the recovered evidence, I explored how damaged file signatures can be restored using hexadecimal analysis, how metadata can reveal information about an image, and how hidden files can be identified and extracted using forensic utilities.

The challenge also demonstrated the importance of preserving original evidence and validating findings rather than relying on a single indicator.

The main takeaway is that files can contain much more than their visible contents suggest. Examining their internal structure, metadata, and embedded data can reveal valuable information during a digital forensic investigation.

**Learn. Practice. Document.**

---

# 13. References

- [ExifTool — Official Website](https://exiftool.org/)
- [Binwalk — Official GitHub Repository](https://github.com/ReFirmLabs/binwalk)
- [Hexedit — Project Documentation](https://github.com/pixel/hexedit)
- [Linux `file` Manual](https://man7.org/linux/man-pages/man1/file.1.html)
- [xxd Manual](https://manpages.debian.org/xxd)
- [GNU Binutils — Strings Documentation](https://sourceware.org/binutils/docs/binutils/strings.html)
- [Info-ZIP — UnZip](https://infozip.sourceforge.net/UnZip.html)
- [Google Maps](https://www.google.com/maps)

---

<div align="center">

**Learn. Practice. Document.**


</div>