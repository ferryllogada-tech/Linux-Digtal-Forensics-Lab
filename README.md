# Linux-Digtal-Forensics-Lab

# Digital Forensics Using ExifTool on Kali Linux

## 1. Introduction

This project documents a practical digital forensics investigation conducted using ExifTool on Kali Linux.

ExifTool is a command-line tool used to read, write and examine metadata embedded in different digital file formats, including JPEG, PNG and MP4.

Digital forensics involves the identification, preservation, examination and analysis of digital evidence to obtain information that may assist an investigation.

The purpose of this practical is to understand how metadata extraction can assist investigators in examining digital files, identifying file characteristics, analysing timestamps and discovering potentially useful information.

## 2. Objectives

The main objectives of this practical are:

1. To install and verify ExifTool on Kali Linux.
2. To understand metadata and its importance in digital forensics.
3. To identify and preserve digital evidence.
4. To calculate SHA-256 hashes for evidence integrity verification.
5. To extract metadata from image and video files.
6. To examine file creation and modification timestamps.
7. To investigate GPS and device information where available.
8. To document forensic observations and findings.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Digital forensic examination environment |
| Oracle VirtualBox | Running Kali Linux in a virtual machine |
| Windows | Host operating system |
| ExifTool 13.55 | Metadata extraction and examination |
| SHA-256 | Cryptographic hashing |
| Linux Terminal | Executing forensic commands |

## 4. Evidence Description

Three digital files were selected for examination:

| Evidence ID | Filename | File Format |
|---|---|---|
| EVD-001 | 20261205_191924.jpg | JPEG |
| EVD-002 | 20261205_191929.png | PNG |
| EVD-003 | VID-20261201-WA0031_edited.mp4 | MP4 |

The files were transferred from the Windows host machine into the Kali Linux virtual machine using VirtualBox Shared Folders.

## 5. Evidence Preservation

Before examining the files, SHA-256 hashes were generated to establish baseline integrity values.

Command:

```bash
sha256sum original_evidence/*
```

The hash values were saved using:

```bash
sha256sum original_evidence/* > reports/original_hashes.txt
```

### SHA-256 Results

| Evidence File | SHA-256 |
|---|---|
| 20261205_191924.jpg | 38edd7fb5ef6e969ed5c56a484f0c0e58ca45ed2acf4f992229ad64a57021efb |
| 20261205_191929.png | 9ff0f62d3e9038250d0f116c1e99771b6e3c1ee00b600c26cc3e0567b72bae93 |
| VID-20261201-WA0031_edited.mp4 | c8e95aa02f538a23857a563841a13120e1c7a4544124a4fbfec8f3bddac501a5 |

These values provide reference hashes for subsequent integrity verification.

## 6. Video Metadata Examination

ExifTool was used to extract metadata from the MP4 video.

Command:

```bash
exiftool working_copies/VID-20261201-WA0031_edited.mp4
```

The examination identified the following properties:

| Metadata | Result |
|---|---|
| File Type | MP4 |
| File Size | 7.5 MB |
| Duration | 41 seconds |
| Width | 478 pixels |
| Height | 850 pixels |
| Frame Rate | 30 fps |
| Compressor ID | avc1 |
| Audio Format | mp4a |
| Audio Channels | 2 |
| Audio Sample Rate | 44100 Hz |
| Average Bitrate | 1.48 Mbps |

### Timestamp Examination

The internal MP4 creation and modification date fields returned:

`0000:00:00 00:00:00`

This indicates that the corresponding timestamp fields contain zero or unset values.

The filesystem-reported modification timestamp was:

`2026:12:10 08:23:00-05:00`

This timestamp describes the recorded filesystem modification time and does not establish the original recording date.

## 7. Metadata Extraction in JSON Format

The following command was used to extract metadata in JSON format:

```bash
exiftool -json working_copies/VID-20261201-WA0031_edited.mp4
```

JSON provides structured metadata that can be stored, analysed and processed by other applications.

## 8. Forensic Analysis

The preliminary examination established:

- The video is an MP4 file.
- Its duration is 41 seconds.
- Its dimensions are 478 × 850 pixels.
- Its video encoding identifier is AVC/H.264.
- Its audio contains two channels.
- Its internal MP4 date fields examined do not contain valid timestamps.

Further investigation is required to examine the JPEG and PNG metadata and determine whether additional information is available.

## 9. Project Status

- [x] ExifTool installation and verification
- [x] Kali Linux environment preparation
- [x] Evidence identification
- [x] SHA-256 hash generation
- [ ] Working-copy integrity verification
- [x] Preliminary MP4 metadata extraction
- [x] Preliminary MP4 metadata interpretation
- [ ] JPEG metadata examination
- [ ] PNG metadata examination
- [ ] GPS metadata examination
- [ ] Final forensic findings and conclusion

## 10. Conclusion

This practical demonstrates how ExifTool can be used to extract and examine metadata from digital files.

It also demonstrates the importance of evidence preservation, cryptographic hashing and careful interpretation of metadata.

The investigation is ongoing, with further examination of image metadata and additional forensic properties planned.


## Practical Screenshots

### 1. Evidence Identification and Hashing

![Evidence Identification](https://github.com/ferryllogada-tech/Linux-Digital-Forensics-Lab/blob/main/screenshots/20261210_162249_edited.jpg?raw=true)

### 2. Creating Working Copies

![Working Copies](https://github.com/ferryllogada-tech/Linux-Digital-Forensics-Lab/blob/main/screenshots/20261210_162320_edited.jpg?raw=true)

### 3. PNG Metadata Extraction

![PNG Metadata](https://github.com/ferryllogada-tech/Linux-Digital-Forensics-Lab/blob/main/screenshots/20261210_162431.jpg?raw=true)

### 4. Video Metadata Extraction

![Video Metadata](https://github.com/ferryllogada-tech/Linux-Digital-Forensics-Lab/blob/main/screenshots/20261210_162616.jpg?raw=true)
---

---

