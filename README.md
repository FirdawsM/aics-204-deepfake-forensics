# AICS-204 Deepfake Forensics Lab

Student: Firdaws Alnuur. Case ID: AICS204-CASE01.
Course: AICS-204 Generative AI Threats and Deepfake Forensics, International Cybersecurity and Digital Forensics Academy (ICDFA).

All media in this repository are synthetic training files supplied by the Academy. They depict no real person, contain no speech and include no cloned voice or production deepfake.

## What I found

- Image: the edited file differs from its reference in one box, (415,190) to (726,266), about 6% of the image. The harmless contrast control had a higher mean difference (4.9614) than the edit (3.607), so location separated the edit from the controls, not size.
- Audio: windows from 1.5 s to 2.25 s differ, peak RMS 0.292973 at 1.75 s, and every other window is exactly 0.0. The splice is at about 1.55 to 2.07 s.
- Video: frames 15 to 17 (counting from 0) differ, with PSNR of about 44 dB against 62 dB or higher elsewhere. The lab script reported 35 of 36 frames different because of encoding alone. mpdecimate leaves 33 of 36 frames on the edit and 36 of 36 on the reference.
- Provenance: all 9 files match training_manifest.json, but the manifest is unsigned, so this proves integrity against the list only. Origin is not established. I make no claim that any file is AI-generated.

## Repository layout

    casefiles/      Academy evidence files and training_manifest.json (unchanged)
    labtools/       Academy lab scripts (unchanged)
    tests/          Academy tests (see the warning below)
    results/        Script outputs, plus my ffprobe and mpdecimate outputs and vm_info.txt
    worksheets/     Completed chain of custody, media analysis matrix, findings and checklist
    history/        Command history, session log and first hash baseline
    screenshots/    Lab screenshots grouped by lab, with an index in screenshots/README.md
    ACADEMY_README.md   The Academy's original README

## How to check my work safely

Do not run labtools/generate_casefiles.py or the test suite on the evidence folder. The generator rewrites the media and the manifest together, so a later hash check would pass even if the evidence had changed. Work on a copy:

    cp -r casefiles labtools tests requirements.txt ~/lab_test/
    cd ~/lab_test
    python -m unittest discover -s tests -v

To verify the real evidence instead, run this from the repository root:

    python labtools/provenance_check.py

## Notes on the records

- history/command_history_lab1.txt and command_history_lab3.txt come from the same shell session and the later file repeats the earlier commands. There is no separate lab 2 or lab 4 history file. Those labs are covered by the screenshots and the saved outputs.
- The command path used to copy the ZIP to the server was not captured in the logs. The server copy and the Kali copy have the same SHA-256 and size.
- I regenerated the media on a copy: 7 of 9 files were byte-identical, but the two videos were not. My best explanation is the FFmpeg version (the supplied videos carry FFmpeg 7.1 tags and my server has 6.1.1). I did not test that explanation.
- The server clock is on UTC and the Kali clock runs about five hours behind it, so I converted all times to WAT from the server's UTC readings.
- Password login over SSH was left on because this is an isolated host-only lab.

## Not in this repository on purpose

Virtual environment, SSH keys and passwords, the temporary tamper-test file, the regenerated test copy, a leftover folder from my earlier AICS-203 lab, and the backup of the blank custody worksheet.

## AI-use disclosure

I used an AI assistant (Claude) for step-by-step lab guidance, extra checks, review of my written answers and drafting the report. I ran every command myself, the numbers come from my own runs, and I checked the text against my screenshots.
