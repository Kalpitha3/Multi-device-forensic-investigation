# Digital Forensics Case Study: Multi-Device Investigation

A summary of the final investigation for Small Scale Digital Device Forensics (CSCI 6638/4438), University of New Haven, Fall 2026. Completed with Tedros Beyan.

> This was a course scenario, not a real investigation. The full report, evidence images and case answers are deliberately left out.

**Skills shown:** mobile forensics, evidence analysis, timeline building, cross-device correlation, forensic reporting.

## Scope

Four forensic images: an iPhone, an external drive, an Android phone and an Android tablet. The task was to recover relevant communications and files, link the people involved, and state what the evidence did and did not show.

## Tools

| Tool | Used for |
| --- | --- |
| Autopsy 4.23.1 | Case management, ingest, keyword search, database review |
| iLEAPP and aLEAPP | iOS and Android artifact parsing |
| The Sleuth Kit and libewf | Converting images and copying file systems |
| John the Ripper | Recovering an encrypted archive's password |

## Method

Followed the NIST collection, examination, analysis and reporting model (SP 800-86), with SP 800-101 for mobile devices. Observations were kept separate from inferences.

## Problems solved

| Problem | What we did |
| --- | --- |
| iLEAPP produced no results from the logical extraction or inside Autopsy | Extracted the file system from the physical image and ran iLEAPP on it. It parsed mainly system settings, so older databases were read directly |
| The Android SMS parser failed on an older database | Copied the database from the image and queried it directly |
| One phone's clock was about a day behind | Measured the offset using messages found on both phones and checked it against server times |
| Many browser entries shared one timestamp | Treated it as a likely import time, not the time of each visit |

## What I learned

- A single artifact can look minor until it is matched with another device.
- Check device clocks before building a timeline.
- Say what was not proven as clearly as what was.

## Limitations

Hash verification results were not documented, and no steganographic content was recovered. A future examination should record hashes and run steganalysis.
