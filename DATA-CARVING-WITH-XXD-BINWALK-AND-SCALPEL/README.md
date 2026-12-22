# MODULE 7: DATA CARVING AND FILE RECOVERY

## DIGITAL FORENSICS PRACTICAL REPORT

### Student Information

| Particulars | Details |
|---|---|
| Student Name | MARIAM BLESSING AJAO |
| Registration Number | C11/26/FCDF/17166 |
| Course | Digital Forensics |
| Module | Module 7 – Data Carving and File Recovery |
| Operating System | Kali Linux |
| Date | 19 December 2026 |

---

## 1. Introduction

This practical focuses on data carving and file recovery techniques used in digital forensics when files cannot be recovered through normal file-system browsing due to missing, damaged or unreliable metadata.

The exercise involves examining raw binary data, identifying file signatures, reconstructing files from hexadecimal dumps, examining embedded metadata, inspecting file-system data units and recovering deleted files from a forensic USB image.

The practical is designed to develop hands-on experience with digital forensic tools while maintaining evidence integrity and documenting all examination activities.

## 2. Objectives

The main objectives are to:

- Understand the importance of data carving when file-system metadata is unavailable or unreliable.
- Examine binary files using hexadecimal analysis.
- Identify JPEG file signatures, including SOI (`FF D8`) and EOI (`FF D9`).
- Reconstruct binary files from hexadecimal dumps.
- Verify file integrity using MD5 and SHA-256 hashes.
- Examine inode, block and sector-level data using The Sleuth Kit.
- Identify and extract embedded content using Binwalk.
- Recover deleted files using Scalpel.
- Prepare a professional forensic report with screenshots, findings and limitations.

## 3. Laboratory Environment and Tools

The practical was conducted using Kali Linux.

The tools used or required for the laboratory include:

| Tool | Purpose |
|---|---|
| `xxd` | Hexadecimal examination and file reconstruction |
| `file` | File type identification |
| `md5sum` | MD5 hash calculation |
| `sha256sum` | SHA-256 hash calculation |
| ExifTool | Metadata extraction |
| `strings` | Extraction of readable content |
| `grep` | Searching for relevant strings |
| The Sleuth Kit | File-system and data-unit examination |
| Binwalk | Embedded file discovery and extraction |
| Scalpel | Deleted file recovery |
| 7-Zip | Extraction of the USB image archive |

## 4. Practical Activities and Progress

### Part A – File Signatures and Hex Analysis

**Status: COMPLETED**

The supplied JPEG evidence file, `J_ub_law.jpg`, was examined using `xxd`.

Activities performed:

- Identified the original JPEG file using the `file` command.
- Examined the first 32 bytes of the image.
- Identified the JPEG SOI signature (`FF D8`).
- Identified the JPEG EOI signature (`FF D9`).
- Generated a complete hexadecimal dump.
- Reconstructed the JPEG using `xxd -r`.
- Calculated and compared the original and reconstructed MD5 and SHA-256 hashes.

**Hash verification results:**

| Algorithm | Original File | Reconstructed File | Result |
|---|---|---|---|
| MD5 | `83a360ac7f7e0ca318e5bfe39f95f137` | `83a360ac7f7e0ca318e5bfe39f95f137` | MATCH |
| SHA-256 | `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` | `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` | MATCH |

**Finding:** The reconstructed JPEG was byte-for-byte identical to the original evidence file, as confirmed by matching MD5 and SHA-256 hashes.

### Part B – Examination of Embedded Metadata-Like Content

**Status: COMPLETED**

The JPEG image was examined using ExifTool and the `strings` utility.

Activities performed:

- Extracted embedded metadata using ExifTool.
- Examined readable character sequences using `strings`.
- Used `grep` to search for relevant metadata-related information.
- Compared readable strings with the metadata extracted by ExifTool.

**Key findings:**

| Metadata Field | Observed Result |
|---|---|
| Camera Manufacturer | NIKON CORPORATION |
| Camera Model | NIKON D4 |
| Image Dimensions | 1920 × 1080 |
| Original Date/Time | 2013:10:08 18:56:21 |
| Modification Date | 2020:08:20 10:20:05 |
| Software | Adobe Photoshop 21.1 (Macintosh) |
| Copyright | HOWARD KORN |
| Keywords | 2013, campus, Merrick School of Business |
| Raw File Name | UB_10-8-13_cam2_0117.jpg |
| Creator Tool | NIKON D4 Ver.1.01 |

**Finding:** The examination recovered useful metadata-related information, including camera details, recorded dates, software information, copyright details and keywords.

Metadata values were treated as recorded file information and not as independent proof of the image's history or authenticity.

### Part C – File-System Analysis and Deleted File Recovery Using The Sleuth Kit

**Status: COMPLETED**

The forensic image `Ch01InChap01.dd` was examined using The Sleuth Kit (TSK) to identify its file-system structure, locate deleted files, examine file metadata and recover selected deleted files.

Activities performed:

- Examined the forensic image using `img_stat` to identify its format, size and sector size.
- Used `mmls` to examine the partition layout. No visible partition-table entries were returned.
- Used `fsstat` to identify and examine the FAT12 file-system structure.
- Used `fls -r` to list allocated and deleted file entries.
- Identified four deleted file entries, including `Billing Letter.doc`, `confirmation.txt`, `letter1.txt` and `Regrets.doc`.
- Examined the metadata of selected deleted files using `istat`.
- Recovered three deleted files using `icat`: `Billing Letter.doc`, `confirmation.txt` and `letter1.txt`.
- Used `file` and `cat` to examine the recovered files and verify their contents and file types.
- Used `blkcat` to inspect sector 237 and save its raw binary contents.
- Calculated MD5 and SHA-256 hashes for the recovered files.

**Key findings:**

| Examination | Result |
|---|---|
| Image Type | Raw |
| Image Size | 1,474,560 bytes |
| File System | FAT12 |
| Sector Size | 512 bytes |
| Deleted Entries Identified | 4 |
| Deleted Files Recovered | 3 |
| Sector Examined | 237 |

**Recovered files:**

| Recovered File | Original Inode | File Size |
|---|---:|---:|
| Billing_Letter_recovered.doc | 8 | 24,064 bytes |
| confirmation_recovered.txt | 11 | 227 bytes |
| ETTER1_recovered.txt | 15 | 121 bytes |

**Finding:**

The examination successfully identified the FAT12 file system and located deleted file entries. Three selected deleted files were successfully recovered and examined. MD5 and SHA-256 hashes were calculated to document the recovered files' digital fingerprints.

The exercise demonstrated how The Sleuth Kit can be used to examine file-system metadata, inspect raw storage sectors and recover deleted files for digital forensic investigation.

### Part D – Embedded File Discovery with Binwalk

**Status: COMPLETED**

**Tools Used:** Binwalk, Python 3, ZLIB, Linux `file`, MD5 and SHA-256.

### Activities Performed
- Examined `120M.7z` using Binwalk.
- Identified embedded font files, a PNG image, JBOOT signatures and four ZLIB-compressed data streams.
- Extracted and decompressed one ZLIB stream using Python.
- Identified the recovered file as a PostScript Type 1 font (CMR12, version 003.002).
- Examined the recovered font information and calculated its cryptographic hashes.

**Recovered File:** `CMR12_decompressed.pfa`

**File Size:** Approximately 12 KB.

**MD5:** `bb0bee811b8e693f1c98f4f347cc2f8e`

**SHA-256:** `04b08e4996cb7b2eb9ef6d97cde6f40f231f300fe7f832dd6cc0e2380e83c6db`

### Findings
The Binwalk examination revealed multiple embedded structures within the `120M.7z` archive, including font data, a PNG image, JBOOT-related signatures and four ZLIB-compressed streams. One ZLIB stream was successfully decompressed, producing a recognisable PostScript Type 1 font.

### Key Findings
- Successfully identified multiple embedded file signatures using Binwalk.
- Recovered a compressed data stream using Python's ZLIB library.
- Identified the recovered content as the CMR12 font, version 003.002.
- Retrieved embedded font information, including its recorded creation date and creator field.
- Calculated MD5 and SHA-256 hashes to establish the recovered file's identity.

**Status: COMPLETED.**

### Part E – USB Image Preparation And Examination

The USB forensic image (`usb_fat_carving.001`) was successfully extracted from `120M.7z` and examined using Kali Linux. The image was identified as a raw DOS/MBR disk image containing a FAT16 file system. Cryptographic hashes were calculated to verify its integrity against the original FTK Imager acquisition records.

### Tools Used
- 7-Zip
- `file`
- `stat`
- `md5sum`
- `sha1sum`
- `sha256sum`
- The Sleuth Kit (`img_stat`, `mmls`, `fsstat`)

Activities include:

- Extracting `120M.7z`.
- Identifying the resulting USB forensic image.
- Calculating MD5 and SHA-256 hashes.
- Examining the image using The Sleuth Kit.
- Confirming the correct partition offset using `mmls`.

**Status: COMPLETED**

### Key Findings
- **Image size:** 124,780,544 bytes (119 MiB).
- **Image format:** Raw DOS/MBR.
- **File system:** FAT16.
- **Partition starting offset:** Sector 128.
- **Sector size:** 512 bytes.
- **Cluster size:** 2,048 bytes.
- **MD5:** `ba4a1d0ba49f4a6667b00a3b3e85e604` — Matched.
- **SHA-1:** `bcc2d49fd49c9521ecb1739f6542c6bf327375ef` — Matched.
- **SHA-256:** `9bfe4b5634ade30764f0e581a4686930f7fab0472378595b789b0cdb248c91d9` — Calculated.


### Part F – Deleted File Recovery with Scalpel
### Tools Used:
Scalpel, Kali Linux Terminal, file, sha256sum, md5sum, zip, unzip, and image viewer.

Scalpel was configured by enabling JPEG Exif and JFIF signatures in `/etc/scalpel/scalpel.conf`. The tool was then executed against the USB forensic image using the following command:

```bash
scalpel -c /etc/scalpel/scalpel.conf -o evidence/recovered/scalpel_output output/usb_extracted/120M/usb_fat_carving.001
```

Scalpel successfully recovered **17 JPEG files**, consisting of 8 Exif images and 9 JFIF images. The recovered files were examined using the `file` command, and the audit log was reviewed. All 17 images opened successfully during visual examination.

MD5 and SHA-256 hashes were generated for all recovered JPEG files, producing 17 records for each hash type. The recovered files, audit log, hash records and screenshots were packaged into `Module7_Data_Carving_Evidence_MARIAM_AJAO.zip`. The archive was tested using `unzip -t`, which confirmed that there were no errors in the compressed data.

Scalpel successfully recovered the JPEG files, and the supporting evidence was preserved in a verified ZIP archive. Scalpel successfully recovered 17 JPEG files from the USB forensic image: 8 Exif files and 9 JFIF files. All recovered images opened successfully, and MD5 and SHA-256 hashes were generated for each file. The audit log and screenshots were preserved, and the evidence ZIP archive passed its integrity test.

**Practical Status: Completed.**

Practical Status: Completed.

**Status: COMPLETED**

Activities include:

- Configuring Scalpel for the required file types, particularly JPEG/JPG.
- Performing file carving against the USB forensic image.
- Reviewing recovered files and identifying their file types.
- Calculating cryptographic hashes.
- Examining the Scalpel `audit.txt` file.
- Opening at least two recovered JPEG images where available.
- Documenting errors and recovery limitations.

---

## 5. Evidence and Output Organisation

The practical evidence is organised within the following working directory:

```text
Module7_Data_Carving_MARIAM_AJAO/
├── evidence/
│   ├── original/
│   └── usb_extracted/
├── hashes/
├── logs/
├── output/
│   ├── binwalk/
│   └── scalpel/
├── reports/
├── screenshots/
├── submission/
└── working/
```

Important outputs generated include:

- `J_ub_law_hex_dump.txt`
- `J_ub_law_reconstructed.jpg`
- `J_ub_law_exiftool_metadata.txt`
- `J_ub_law_strings.txt`
- Original and reconstructed MD5 hash records.
- Original and reconstructed SHA-256 hash records.

Screenshots and supporting evidence are maintained in the `screenshots` directory.

## 6. Forensic Integrity

The original JPEG evidence was preserved, and a separate reconstructed copy was created for analysis.

MD5 and SHA-256 hashes were calculated to verify the integrity of the reconstructed image.

The matching hash values confirmed that the reconstruction process did not alter the binary contents of the original image.

All findings are based on the observed command outputs and available evidence. Metadata information is treated cautiously because embedded metadata can be modified or inherited.

## 7. Progress Summary

| Practical Section | Activity | Status |
|---|---|---|
| Part A | JPEG signatures, hexadecimal analysis and reconstruction | COMPLETED |
| Part B | Metadata and strings examination | COMPLETED |
| Part C | TSK data-unit examination | COMPLETED |
| Part D | Binwalk embedded-file discovery | COMPLETED |
| Part E | USB image preparation and examination | COMPLETED |
| Part F | Deleted file recovery using Scalpel | COMPLETED |

## 8. Submission Requirements

The final laboratory submission will contain:

1. A professional PDF forensic report documenting the practical activities, commands, screenshots, findings and limitations.
2. A ZIP archive containing recovered/carved evidence files, hash records and supporting outputs.
3. Screenshots demonstrating the required forensic procedures.
4. Evidence of successful recovery and examination of at least two JPEG images where available, or documented recovery limitations.

The original forensic evidence image will not be included in the submission ZIP unless specifically requested by the instructor.


## 9. Conclusion

This practical, **Lab 3 – Data Carving and File Recovery**, demonstrates how digital forensic tools and techniques are used to examine, identify, extract and recover digital evidence when file-system metadata is missing or unreliable.

The practical covers hexadecimal analysis and file reconstruction using `xxd`, metadata and string analysis using ExifTool and `strings`, file-system examination using The Sleuth Kit, embedded file identification and extraction using Binwalk, and deleted file recovery using Scalpel. Cryptographic hashes (MD5 and SHA-256) are used to verify evidence integrity throughout the examination.

Overall, the practical highlights the importance of file signatures, metadata analysis, data carving, evidence preservation and proper documentation in digital forensic investigations. It also demonstrates how these tools work together to support reliable and repeatable file recovery.

**Completion Status:** Completed.


---

**Student:** MARIAM BLESSING AJAO  
**Registration Number:** C11/26/FCDF/17166  
**Course:** Digital Forensics  
**Practical:** Module 7 – Data Carving and File Recovery
