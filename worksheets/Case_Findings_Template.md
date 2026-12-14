# AICS-204 Case Findings

- Student ID: 2026-AICDF-16701
- Case ID: AICS204-CASE01
- Date, time (WAT) and analyst: 2026-12-14 11:03 WAT (hash run); Firdaws Alnuur
- Evidence source and authorization: Academy-supplied synthetic training dataset (casefiles.zip) for the AICS-204 practical. No real people, speech or production deepfakes. Used only inside the isolated lab.
- Original filename, hash, size: casefiles.zip; SHA-256 73caa4f1c5e301cdb1a327ef2c0e2d2bf5028fcc200666fce9345d13a9800561; 325893 bytes. Nine extracted files are listed in worksheets/Chain_of_Custody.csv (E01 to E09).
- Acquisition and storage: ZIP held unchanged at ~/casefiles.zip on aics204-server; extracted copy in ~/AICS204_Lab/casefiles. An identical copy (same hash and size) exists on the Kali workstation. The transfer path was not captured in the logs.
- Preservation actions and tools: sha256sum, hash_inventory.py and provenance_check.py (PASSED for all 9 records, three times: before analysis, after analysis, after the tests). Test suite run on a copy only. No write blocker or read-only mount was used; reads changed access times.
- Hypothesis and alternative explanations: Each edited file differs from its reference. Alternatives: legitimate annotation or re-render (image); authorised re-recording or processing change (audio); frame-rate conversion, dropped frames or encoder stall (video). Benign controls (JPEG recompression and contrast change) also changed pixels.
- Examination steps and exact commands: see the report appendix and the saved outputs in results/ and history/. Main steps: hash inventory, exiftool, image_triage.py with three queries, audio_triage.py, video_triage.py, FFmpeg psnr and mpdecimate, validation_metrics.py at three thresholds.
- Observed metadata and artifacts: images carry no camera, software or author tags; both audio files are PCM 16-bit 16 kHz mono 3.000 s; both videos are H.264 800x480 6 fps 36 frames 6.0 s with the same encoder tags.
- Reference comparison evidence: image changed box (415,190) to (726,266), mean difference 3.607 (JPEG control 1.3119, contrast control 4.9614); audio windows at 1.5 s, 1.75 s and 2.0 s differ, peak RMS 0.292973; video frames 15 to 17 (counting from 0) with PSNR about 44 dB against 62 dB or higher elsewhere; mpdecimate leaves 33 of 36 frames on the edit and 36 of 36 on the reference.
- Synthetic media indicators and counter-indicators: none assessed. Nothing in this lab tests for AI generation, and no such claim is made. ELA-style residuals lit up edges in all three images alike.
- Reliability and false-positive considerations: the contrast control had a higher mean difference than the real edit; the JPEG control changed about three quarters of the image; 35 of 36 video frame hashes differed from encoding alone; detector scores are instructor-written teaching data, and no threshold fixes both false positives and misses.
- Confidence level (with rationale): high that the three edited files differ from their references (localised, repeatable, matches the generator). Low for origin, because the manifest is unsigned and no signed provenance exists.
- Conclusion: edited relative to the references; origin unproven; AI generation not assessed and not claimed.
- Escalation and recommended verification: obtain originals or signed C2PA Content Credentials before saying anything about origin; corroborate with independent sources; never report AI generation from ELA, missing metadata or hash results alone.
