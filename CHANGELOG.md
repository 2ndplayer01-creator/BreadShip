# BreadShip release notes

## 0.3.4

**BreadShip 0.3.4 · Windows and Linux x64**

BreadShip stores workspace history in SQLite. During migration, you can review the last saved state before conversion. The original history is retained. Opening an older conversation does not resubmit its tasks or approvals.

**VirusTotal results at the time of scanning**

- [Windows installer](https://www.virustotal.com/gui/file/55dec1ffeb885122693481df0c80caf351837a3f7b7d0db4ed8775ef69d4dc8b/detection) — **2/48** detections. Arctic Wolf reported `Unsafe` and Trapmine reported `Suspicious.low.ml.score`. Microsoft reported `Undetected`.
- [Linux AppImage](https://www.virustotal.com/gui/file/da90daa7ff16eda3c6ab15463b8c5976301daa480c5d6d2ee6f3e12d6811eb5f/detection) — **0/63** detections.

We are aware of both Windows alerts. We will investigate what triggered them and whether either is a false positive. We will work to address the findings in the next update. Neither alert has been confirmed as a false positive.

**Upgrading directly from 0.2.8**

- **Windows** — Save your work and let active tasks finish. Leave BreadShip open and run the verified full installer `BreadShip.Setup.0.3.4.exe` directly. The old **Update** button cannot complete this migration. Quit from the system tray when prompted, review the saved history, then open 0.3.4 from the normal shortcut when asked.
- **Linux** — Save your work, quit BreadShip completely and keep the original AppImage. Verify `BreadShip-0.3.4-linux-x64.AppImage`, make it executable and open it in a graphical session. Review the saved history before continuing.

No intermediate release is required. Verify each download against its matching `.sha256` file. If migration stops, keep the original files and follow the recovery prompt. Do not open a converted profile with an older version.

The full Windows installation and upgrade sequence was not tested end to end for this release.

## 0.2.8

**Unsigned beta for Windows x64 and Linux x64**

- The Windows updater fixes a backup failure that could stop setup after the download reached 100%. If you encounter this on 0.2.6 or 0.2.7, you may need a one-time [direct installation](README.md#downloads).
- Windows shows separate progress for downloading the package and preparing the update helper. BreadShip verifies the installed version before restart and preserves recovery images.
- **Environment and production** shows the last verified local or SSH revision, check time, pending revision and latest recorded result. Vercel provides a dashboard link only. Its deployment status remains unverified.

Microsoft Defender found no threats in either package. At the time of scanning, VirusTotal reported 0/49 detections in the [Windows security scan](https://www.virustotal.com/gui/file/75445d64858c35ca66df140d0e41af1b8ed94bdc2eb1d9af8e0602becc7e2b7c) and 0/63 in the [Linux security scan](https://www.virustotal.com/gui/file/52579dcae3a5bdac2a669cafcefe7d702f0ae78067c49cf7ba872b343750e776). Full live updater testing and graphical Linux startup remain unverified.

## 0.2.7

- Clean Ship keeps managed build staging out of recovery archives. Review a private archive locally, check the byte counts and confirm removal only for exact copies recoverable from retained installers.
- Reopen an interrupted review to reconcile the remaining files with the original inventory. History, source, credentials, notices and uncertain files stay protected.

## 0.2.6

**Beta preview for Windows x64 and Linux x64**

- Install this version manually if you use 0.2.5. Future updates can be verified in the app. Automatic downloads and restart when idle are optional under Help.
- Check branch status beside each linked folder. Project and tab icons stay visible after opening Project GitHub.
- Refresh an expired release preview with your draft intact. Review the current inputs and confirm again. Follow each upload and verification step.
- Jump between tutorial chapters in English or Brazilian Portuguese. Prepare a local feedback summary under Help.

## 0.2.5

**Published beta for Windows x64 and Linux x64.**

- Open **Work → Clean Ship** to review fixes before delivery. Keep history or review a first-release baseline. Keep older installers locally, verify published assets or archive selected copies privately. Local removal requires a separate review after GitHub verification. Local MCP opens the same draft for your review.
- Refactor guidance now follows the interface language in all three approval modes.
- Keep your Git history by default. **Project GitHub** offers a separate reviewed first commit for selected files, with private recovery data and an unchanged original remote.
- Choose an exact model from OpenAI, Google, Claude, OpenRouter or local Ollama. Configure each integration independently. No AI provider executable ships with the app.
- Attach files to a request or answer. Follow pending questions and approvals in **Tasks**, then return to the source conversation.
- Switch between English and Brazilian Portuguese, including the tutorial and conversation labels. Messages and drafts retain their original wording.
- Use the Windows installer or the Linux AppImage. The Linux launcher checks sandbox availability before startup. Both packages include library notices, corresponding source material and replacement instructions.

See the [setup and workflow guide](README.md) for requirements.
