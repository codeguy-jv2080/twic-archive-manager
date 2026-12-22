# TWIC Archive Manager

> **Please support Mark Crowther and The Week in Chess.**
>
> This app relies on the TWIC archives Mark provides. If you find it useful, please consider **[donating through the official TWIC website](https://theweekinchess.com/)** to support his work and help keep the site going. Use the donation options on the site to contribute directly to TWIC.

This is the advanced/reference guide. New users: start with the separate [Beginner Guide](BEGINNER_GUIDE.md), including installer download and first-run instructions. Published setup files are listed under [GitHub Releases](https://github.com/codeguy-jv2080/twic-archive-manager/releases).

A standalone Windows desktop app for downloading and extracting The Week in Chess (TWIC) archives. Save different archive locations and issue selections, sync them manually or on a schedule, and optionally combine extracted PGNs into one file.

**[Watch the TWIC Archive Manager demo on YouTube (2:04)](https://youtu.be/KmDcQfYpEMo)** · [View screenshots](#screenshots)

See how to save a setup, sync the latest five issues, extract ZIPs you already have, combine an issue range, and schedule weekly updates.

The interface uses Python and PySide6 (Qt). It does not require a browser, FastAPI server, or localhost connection. The packaged app includes its Python runtime, so a separate Python installation is not needed to use it. Internet access is needed for downloads and, when required by your selection, to identify the newest TWIC issue; settings and archive files stay on your computer or your chosen network drive.

## Known release limitations (0.1.2)

- **Unsigned installer and portable app:** both `TWIC-Archive-Manager-Setup.exe` and the portable `TWIC Archive Manager.exe` have no digital signature. Windows may display an unknown-publisher or security warning when installing or launching them. Using the portable version does not guarantee avoiding these warnings.
- **No clean-Windows installation test:** this release has not been tested on a pristine Windows VM or a new Windows account. Tests with isolated empty app storage passed, but they are not a clean operating-system installation test.
- **Installer lifecycle checks were not repeated for 0.1.2:** earlier installation, upgrade, uninstallation, and data-preservation results are documented in the [September 7 verification report](docs/installer-verification.md). Interactive installer screens were not tested.

## Features

- Multiple named Saved Setups, each with its own archive folder, issue selection, download options, and optional schedule.
- Download PGN ZIPs, CBV ZIPs, or both.
- Select the latest number of issues, an inclusive issue range, or a starting issue through the newest available issue.
- Optional ZIP extraction and a choice to keep or delete ZIPs after extraction.
- Manual **Extract ZIP** button for existing downloads, without another sync or download.
- Extract into shared PGN and CBV folders without adding per-issue subfolders.
- Create a combined `twic-all.pgn` manually or optionally after a sync. Automatic combining is off by default.
- Manually combine an inclusive issue range using extracted PGNs, downloaded ZIPs, or both, without downloading again or deleting ZIPs.
- Optional daily, weekly, or monthly Windows Task Scheduler runs. Scheduling is off by default.
- Visible Activity messages, progress, errors, cancellation during sync, and a Clear Activity button.
- Prevent simultaneous sync/combine operations from writing to the same archive folder on the same Windows computer.
- Light / Dark button with a remembered preference; the existing dark theme remains the default.
- Optional per-user Windows installer, alongside the unchanged portable launch method.

## Screenshots

**Sync the latest five issues · Dark mode**

In this example, issue 1669 is already extracted. Sync downloads and extracts the remaining four issues. The Activity panel shows progress for each file.

![Dark mode showing Sync extracting issue 1672, the fourth of five issues](docs/screenshots/sync.png)

**Combine a specific range · Light mode**

With **Issue range** set to 1669–1673, **Create Combined PGN** combines just those five issues into `twic-all.pgn`. Leave automatic combining unchecked if you only want that range. When enabled, automatic combining after Sync writes **all extracted issues** to the same file.

![Light mode showing the selected range of 1669–1673 and confirmation that five PGNs were combined](docs/screenshots/combine.png)

## Launch the app

Open this executable in the built project:

```text
dist\TWIC Archive Manager\TWIC Archive Manager.exe
```

Keep the executable together with the other files and folders inside `TWIC Archive Manager`. The portable build runs without an installer; the executable is not a single-file distribution. Build output is not committed to the repository.

### Optional installed version

`dist\TWIC-Archive-Manager-Setup.exe` packages the same portable build. It installs for the current Windows user under `%LOCALAPPDATA%\Programs\TWIC Archive Manager`, adds a Start menu shortcut, and offers an optional desktop shortcut. It does not require administrator privileges or install Python separately.

The installer does not move, delete, or replace the portable folder. The installed app has a separate settings database and starts with no Saved Setups; it does not import the portable app's data or theme choice. Each version manages its own schedules, including when setup names are identical.

Upgrades reuse the installed location and preserve that installed app's own settings. Uninstall removes only installed program files and installed-version TWIC tasks whose executable path points to that installation; it preserves both settings databases, archives, and the portable copy. The installer asks for running app processes to be closed and does not force-close or restart them.

## Create a Saved Setup and sync

1. Click **New** under Saved Setups.
2. Enter a descriptive **Name** and choose an **Archive location**. This can be a local folder or an accessible network folder, such as `\\server\share\TWIC`.
3. Select **PGN**, **CBV**, or both. These choices download ZIP archives containing the selected format.
4. Choose whether to extract the ZIPs, keep them after extraction, and automatically create a combined PGN. Leave automatic combining unchecked unless you want it.
5. Under **What to Download**, choose the issues to include.
6. Click **Save Setup**, then **Sync**. Watch Activity for progress and the final result.

### What to Download

| Selection | What it includes |
| --- | --- |
| Latest number of issues | The newest N issue numbers, calculated from the newest issue. |
| Issue range | Every issue number from the first through the last, including both endpoints. No archive-page lookup is needed. |
| From issue through newest | Every issue number beginning at the chosen number and continuing through the newest issue. |

**Sync always follows the selected issue range or mode.** It does not replace that selection with a hidden "last downloaded issue" marker.

Manual Sync uses the current **What to Download** selection. Scheduled runs use the selection stored with **Save Setup**. Save changes to the archive location, formats, and extraction options before syncing; those settings are read from the saved setup.

### Manage Saved Setups

- Select a setup in the list to load its settings.
- To update it, keep its name, edit its settings, and click **Save Setup**.
- To add another, click **New** and use a different name. Saving a selected setup under a different name also creates another setup instead of replacing the original.
- **Delete** removes the selected setup after confirmation, along with its applied schedule. It does not delete downloaded ZIPs, extracted files, or combined PGNs.

## How Sync handles files

Sync constructs the numbered PGN and CBV ZIP download addresses for your selection and checks the files already in the archive folder. Issues do not have to appear on an archive page to be requested. Only **Latest number of issues** and **From issue through newest** read TWIC's main page to determine the newest issue number; splitting the archive listing across pages does not limit your range. An unavailable ZIP is reported in Activity, and Sync continues with the remaining downloads.

- With **Extract ZIP files** off, it downloads missing ZIPs and skips ZIPs already present. The ZIPs are kept regardless of the "keep after extraction" setting because no extraction takes place.
- With extraction on, it extracts existing ZIPs when the corresponding extracted issue is missing, downloading a ZIP first if needed.
- Already-extracted issues are not extracted again. With **Keep ZIP files after extraction** on, a missing ZIP is downloaded even if the extracted issue is present. With it off, an existing ZIP for an already-extracted issue is removed during Sync.
- Presence is determined from files and TWIC issue filenames, not from per-issue SQLite records. Sync does not remove older issues merely because they fall outside your current selection.

The completion counts refer to ZIP downloads, already-present issue/format items, and ZIPs extracted—not numbers of chess games.

Downloads are written directly to their final ZIP filenames. There is no automatic retry, resume, `.part` staging, file hashing, or repair. If a download is interrupted and leaves an incomplete ZIP, remove that affected ZIP before syncing again.

## Where archive files go

Inside each setup's **Archive location**:

```text
Your archive folder\
├── Downloads\
│   ├── PGN\                 PGN ZIP downloads
│   └── CBV\                 CBV ZIP downloads
├── Extracted\
│   ├── PGN\                 Extracted PGN files
│   └── CBV\                 Extracted CBV files
├── Combined\
│   └── twic-all.pgn         Created only when combining is requested
└── .twic-archive-manager\
    └── logs\               Currently created but not used for run history
```

The app keeps the download filenames supplied by TWIC and adds no per-issue extraction folders. The combined output is separate from the individual extracted PGNs.

## Manually extract downloaded ZIPs

Select a Saved Setup and click **Extract ZIP**. It extracts the existing TWIC ZIPs in that setup's `Downloads\PGN` and/or `Downloads\CBV` folders, according to the setup's PGN/CBV choices, into the corresponding `Extracted` folders. Already-extracted issues are skipped. Save any changes to those choices or **Keep ZIP files after extraction** before clicking the button.

This action uses all existing TWIC ZIPs in the selected format folders, not the **What to Download** selection. It makes no website requests, downloads nothing, and does not combine PGNs. You do not need to turn on the **Extract ZIP files** option for this manual action; that option controls Sync. **Keep ZIP files after extraction** still applies. Activity shows progress and errors, and cancellation stops before the next ZIP. Other operations cannot run in the same window while extraction is running.

## Create a combined PGN

Select a Saved Setup and click **Create Combined PGN**. To combine a particular range, choose **Issue range** under **What to Download**, enter the first and last issue, and click **Save Setup** before combining. The result is written in ascending issue order to `Combined\twic-all.pgn`.

**The three Options checkboxes do not need to be checked for this button.** It extracts missing PGNs even when **Extract ZIP files** is off, always keeps its ZIP inputs even when **Keep ZIP files after extraction** is off, and does not require **Automatically create combined PGN**. These settings still control Sync and the separate **Extract ZIP** action as described above.

**Want every available issue in your range? Sync first if your local files are not up to date.** Select **PGN**, choose the range, save the setup, and click **Sync** to download missing ZIPs. Review Activity for failures or unavailable issues, then click **Create Combined PGN**. You can leave **Extract ZIP files** and automatic combining off for this download-then-combine workflow. If you do enable extraction during Sync and want to retain the ZIPs, also enable **Keep ZIP files after extraction**.

Selecting beyond your local files does not trigger downloads when combining. For example, if you select **1600–1650** but have only **1600–1640**, the button combines those available issues and reports the missing count in Activity. The result is a partial-range file; if no selected issues are available, the previous combined file is not replaced.

- With **Issue range** selected, only issues within that inclusive range are combined. Other extracted issues and ZIPs are left alone.
- It uses existing TWIC-named PGNs in `Extracted\PGN`. When a selected issue is not extracted, it extracts the matching PGN from its existing ZIP in `Downloads\PGN` first. This works even with the Sync extraction option off.
- ZIPs used by **Create Combined PGN** are always kept, regardless of **Keep ZIP files after extraction**. Existing PGNs are not overwritten. The button makes no website requests and downloads nothing.
- Issues missing locally are reported in Activity; available issues are still combined. If no matching PGNs or usable ZIPs exist, the previous combined file is left unchanged. A damaged ZIP or one without its matching PGN reports an error before replacing the combined file.
- The other selection modes retain the existing combine-all behavior: all locally available TWIC PGNs are used, including those extracted from existing ZIPs. They do not restrict combining to the latest count or starting issue.
- It rebuilds/replaces `twic-all.pgn`; it does not append another copy to the previous combined file. The individual source files remain unchanged.
- It joins the PGN contents without editing games or removing duplicate games.
- It does not combine CBV files or convert PGNs into ChessBase or Scid databases.

To run combining automatically after syncs, check **Automatically create combined PGN after download/extraction** and click **Save Setup**. PGN downloading must also be enabled. Automatic combining retains its existing behavior: it combines all available extracted PGNs, not just the selected range, and does not separately extract remaining ZIPs. Available extracted PGNs are combined even if a requested ZIP is unavailable; download failures remain visible in Activity. Canceling a sync does not trigger automatic combining. Otherwise, combining happens only when you click its button.

## Automatic scheduling

1. Save and select the setup you want Windows to run.
2. Choose **Daily**, **Weekly**, or **Monthly** under **Automatic schedule**.
3. Set the time and, where applicable, the weekday or day of the month.
4. Click **Apply Schedule** to create or update the Windows task.

**Save Setup does not apply schedule changes.** Use **Apply Schedule** for that. To turn scheduling off, choose **No automatic schedule** and click **Apply Schedule**.

The desktop app does **not** need to stay open. Windows Task Scheduler launches the executable's background `sync` command using the saved setup. Keep the computer on and awake, with the required Windows user session and access to the archive folder and internet; the app does not configure wake-from-sleep or missed-run catch-up.

Click **View Windows Task** to see the task's actual Windows details, including its next run, last run time, and last result. For a completed app run, result `0` means success. This is the place to check a scheduled run; opening the app does not load its past Activity output.

If you move the portable application folder, open it from the new location and click **Apply Schedule** again for each scheduled setup so Windows uses the new executable path.

## Activity and Status

**Activity** is the large message area in the main window. It shows actions and errors from the current app session. **Status** is the short current-operation or completion message above it; the progress bar shows operation progress.

- **Clear Activity** clears the visible messages and resets Status/progress. It does not delete files, Saved Setups, or schedules. It is available when no operation is running.
- **Cancel Current Operation** requests cancellation of a running sync. A pending network operation may need to return or time out before cancellation takes effect. Completed downloads and extracted files are not rolled back.
- Activity is not saved as a persistent history and does not receive output from separate scheduled runs.

## Saved settings

Saved Setups, their options, their applied schedule settings, and the Light / Dark preference are stored separately in SQLite:

```text
Portable:  %LOCALAPPDATA%\TWIC Archive Manager\state\twic-archive-manager.db
Installed: %LOCALAPPDATA%\TWIC Archive Manager\installed-state\twic-archive-manager.db
```

Windows Task Scheduler stores the actual scheduled tasks separately. There is no per-issue download-tracking database or persistent last-downloaded marker.

The databases stay in your Windows user profile, not in an application folder or network archive folder. Moving an application folder alone does not transfer Saved Setups to another computer. The installer adds `twic-installed.flag` beside its executable to select installed storage; it contains no settings or personal data. The portable build does not contain this marker. Existing portable data is neither copied nor modified when installed storage is initialized.

## Development

The application uses Python 3.10+, PySide6, the standard-library SQLite module, and Nuitka for the Windows build.

From the repository folder in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m app
```

Run tests:

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

Close the app before rebuilding its existing portable distribution:

```powershell
.\scripts\build_portable.ps1
```

To build the installer, install [Inno Setup 6](https://jrsoftware.org/isdl.php) on the build machine, then run:

```powershell
.\scripts\build_installer.ps1
```

This rebuilds the canonical portable app and packages it as `dist\TWIC-Archive-Manager-Setup.exe`. Use `-SkipPortableBuild` to package an already-current portable build, or `-Compiler "C:\path\to\ISCC.exe"` for a nonstandard compiler location. The installer version comes from `pyproject.toml`. No GitHub workflow changes are required.

Publishing is separate from building: attach `TWIC-Archive-Manager-Setup.exe` to a GitHub Release so the beginner guide's download instructions have an installer asset to point to. No installer is uploaded by either build script.

Create the portable download from the same build:

```powershell
.\.venv\Scripts\python.exe scripts\package_portable.py
```

This writes `dist\TWIC-Archive-Manager-Portable.zip` in place, including the user guides and license documents. Packaging rejects unexpected files and checks bundled license documents against the source copies. Saved Setups, preferences, databases, logs, and archives must remain outside the distribution.

For a release, commit the source used for both packages and create a new version tag at that exact commit. Upload the portable ZIP and Setup.exe to that tag's release so its automatic **Source code** downloads match the binaries. Do not move an existing published tag to a different commit.

See [Known release limitations](#known-release-limitations-011) above and the [verification report](docs/installer-verification.md) for the scope and dates of the installer checks.

For background/terminal use, the app also supports `sync --profile "Setup name"` and `combine --profile "Setup name"`. For example, from the repository folder:

```powershell
.\.venv\Scripts\python.exe -m app sync --profile "Main TWIC archive"
.\.venv\Scripts\python.exe -m app combine --profile "Main TWIC archive"
```

These commands use the saved setup and return an exit code: `0` for success, `1` for an operation failure, `2` for invalid configuration or no PGNs to combine, `3` for an unavailable archive folder, and `4` for cancellation.

The terminal `combine` command retains combine-all behavior and can extract missing PGNs from local ZIPs; it does not apply the setup's saved issue range. Use the desktop **Create Combined PGN** button for range-limited combining.

## License

TWIC Archive Manager is licensed under GPL-3.0-or-later. See `LICENSE` and `THIRD_PARTY_NOTICES.md`.
