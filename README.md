# LiveCaptionSaver
A lightweight PowerShell script that automatically saves Windows Live Captions into a single text file in real time. No additional software, Python, API keys, or audio recording required. Runs locally using built-in Windows components.

# Windows Live Captions to TXT

Save Windows 11 Live Captions to a single, searchable text file while you watch a lecture, follow a demo, or listen to a talk. The script runs in Windows PowerShell and uses built-in Windows components. No Python, extra apps, or API keys are required.

## Quick start

1. Press **Win + Ctrl + L** to open Live Captions. If prompted, finish downloading the language files. Choose the language spoken in your video.
2. Open [Save-Captions.txt](./Save-Captions.txt). Review the script, then copy the entire file using GitHub’s **Copy raw file** button.
3. Press **Win + R**, type `powershell`, and press **Enter**. Paste the script and press **Enter** if needed.
4. When PowerShell displays `Ready.`, start playback. Keep both Live Captions and PowerShell open. Look for `Saving captions.` after the first words appear.
5. At the end, wait for the final words to appear. Switch to PowerShell and press **Ctrl + C** to stop.

**First run?** Try a 30-second clip. Open the file at the path printed by PowerShell and check that the beginning and end are there. Run the script again for the full session.

## What gets saved

Each run creates one UTF-8 text file on your Desktop once caption text is available. The date and time in the filename identify the session.

```text
Transcript-20270101-143025-123.txt
```

The file contains plain text without speaker labels or per-line timestamps. PowerShell refreshes the file about once per second when the text changes. Wait until capture stops before editing it, or the next update may overwrite your edits.

## How it works

Windows generates the captions. The script uses Windows UI Automation to find the `CaptionsTextBlock` element in the Live Captions window and reads it roughly four times a second. It compares consecutive snapshots to keep overlapping words from appearing twice as the text scrolls.

Windows can revise a phrase as more speech comes in. Those revisions and fast scrolling can cause missing or repeated words. Review important details such as names, numbers, and code. The script cannot recover captions that scrolled away before it started.

## Troubleshooting

| What you see | What to try |
| --- | --- |
| `Caption text unavailable` | Play a few seconds until words appear in Live Captions, then paste the script again. If it persists, your Windows build may expose the text differently. |
| `Ready.` but no file | Check that spoken words appear in Live Captions. The file is created only after the script reads text. |
| `Caption window lost` | Reopen Live Captions and run the script again. The next run creates a separate file. |
| Text from another app | Pause other audio sources. The script saves whatever Windows displays in the caption window. |

## Privacy

The script reads displayed text. It makes no audio recording or network requests. If your Desktop syncs to a cloud service, that service may upload the transcript. Only save content you have permission to transcribe, and keep private transcripts out of the repository.




<img width="428" height="497" alt="image" src="https://github.com/user-attachments/assets/2acc1787-2004-4036-b10b-0603dfd3c0ab"  />
