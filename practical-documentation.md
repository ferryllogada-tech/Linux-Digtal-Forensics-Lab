# DIGITAL FORENSICS USING EXIFTOOL ON KALI LINUX

## 1. Introduction

ExifTool is a command-line utility used to read, write and examine metadata embedded in digital files, including images and videos.

In digital forensics, ExifTool helps investigators examine digital evidence by extracting information such as file properties, timestamps, camera details, GPS coordinates and editing software information.

This practical demonstrates the use of ExifTool to investigate JPEG, PNG and MP4 files using Kali Linux.

## 2. Verify ExifTool Installation

Run the following command to check whether ExifTool is installed:

```bash
exiftool -ver
```

The `-ver` option displays the installed ExifTool version.

**Observation:**

ExifTool version 13.55 was successfully identified.

![ExifTool Version](screenshots/04-exiftool-version.png)

## 3. Create a Working Directory

Navigate to the Desktop:

```bash
cd ~/Desktop
```

Create the forensic working directory:

```bash
mkdir digital_forensics
```

Navigate into the directory:

```bash
cd digital_forensics
```

Create the required subdirectories:

```bash
mkdir original_evidence working_copies reports
```

These directories serve the following purposes:

- `original_evidence`: Stores original evidence files.
- `working_copies`: Stores copies used during examination.
- `reports`: Stores extracted metadata and forensic reports.

Verify the directories:

```bash
ls -l
```

![Directory Structure](screenshots/05-directory-structure.png)

## 4. Identify Evidence Files

The following command was used to list the evidence files:

```bash
ls -lh original_evidence/
```

To identify the actual file formats, execute:

```bash
file original_evidence/*
```

Three evidence files were identified:

| Filename | Format |
|---|---|
| 20261205_191924.jpg | JPEG |
| 20261205_191929.png | PNG |
| VID-20261201-WA0031_edited.mp4 | MP4 |

![Evidence Identification](screenshots/01-evidence-hashing.jpg)

## 5. Generate SHA-256 Hashes

Run:

```bash
sha256sum original_evidence/*
```

This command calculates SHA-256 cryptographic hashes for the evidence files.

Save the results:

```bash
sha256sum original_evidence/* > reports/original_hashes.txt
```

View the saved results:

```bash
cat reports/original_hashes.txt
```

The hashes provide baseline values for subsequent file integrity verification.

![SHA256 Hashes](screenshots/01-evidence-hashing.jpg)

## 6. Create Working Copies

Copy the evidence files:

```bash
cp original_evidence/* working_copies/
```

Verify the copied files:

```bash
ls -lh working_copies/
```

Calculate their hashes:

```bash
sha256sum working_copies/*
```

Compare these values with the original hashes to verify that the working copies are identical.

![Working Copies](screenshots/02-working-copies.jpg)

## 7. Extract PNG Metadata

Run:

```bash
exiftool working_copies/20261205_191929.png
```

ExifTool extracts available metadata from the PNG image, including image dimensions, bit depth, colour information and other available properties.

![PNG Metadata](screenshots/03-png-metadata.jpg)
