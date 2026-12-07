# Checking the proxy for Telegram

A two-part open-source tool for collecting public Telegram MTProto proxies and checking which ones actually work on a given Windows PC. The same app can also run headless on an office Windows 10 VM and refresh a shared Google Doc for staff who do not have a PC at hand.

**Status:** specified. Requirements and design decisions were agreed on 7 December 2026. The repository is public and currently holds the specification; the code is planned and not written yet.

Repository: [bloodgreedy-sys/Checking-the-proxy-for-Telegram](https://github.com/bloodgreedy-sys/Checking-the-proxy-for-Telegram).

## Overview

Company PCs need working Telegram proxies, but they sit on different internet providers. A proxy that works in one office can fail in another. Public lists also go stale quickly and are scattered across Telegram channels and third-party files.

The project is split into three parts:

1. **A central collector**, run every 2 hours by GitHub Actions, gathers proxies from known public sources, removes duplicates, checks them with a TCP probe and a real MTProto connection to Telegram, and publishes a single `proxies.json` file in this repository. Only entries that passed both checks (`tcp_ok: true` and `mtproto_ok: true`) are published. The collector does not write the Google Doc and needs no Google credentials.
2. **A portable Windows app** (Windows 7, 8, and 10) downloads that file, checks each proxy locally by opening a real MTProto connection to Telegram through the PC’s own provider, and copies every working address to the clipboard as a `https://t.me/proxy?…` link.
3. **A publisher**, the same exe in headless mode (`CheckingProxy.exe --publish`), runs every 2 hours on a Windows 10 VM at the company office. It checks proxies through the local Russian ISP and rewrites a shared Google Doc with up to 20 working links.

The collector’s MTProto check runs on GitHub-hosted servers abroad. A proxy that works there may still fail on a Russian ISP, so the Windows app always re-checks locally, and the shared document is filled from the office VM. The app does not have to scrape Telegram channels itself. If GitHub is blocked on a site, it can fall back to a jsDelivr mirror and, if needed, to proxies from its own backup list. A built-in starter set lets it boot even when the local store is empty.

## Motivation

- The same published proxy list is not equally usable on every ISP.
- Sources live in Telegram, so the checker itself may need a proxy to reach the network.
- An open TCP port is not enough: a proxy is counted as working only if Telegram can actually be reached through it.
- Some employees have no PC at hand and need a stable, shareable list in a document.
- The people who will use the app should not have to run scripts or edit config files. They need two large buttons, a progress line, and a clipboard copy of every address that worked on their machine.

## Architecture

```mermaid
flowchart LR
  subgraph sources [Public sources]
    TG[Telegram channels]
    LISTS[Public MTProto lists]
  end
  subgraph stage1 [Stage 1 — collector every 2 hours]
    GA[GitHub Actions]
    JSON["proxies.json"]
  end
  subgraph pub [Publisher on office Win10 VM]
    EXE["CheckingProxy.exe --publish"]
    GDOC[Shared Google Doc]
  end
  subgraph stage2 [Stage 2 — Windows app]
    DL[Download with fallback]
    CHK[Local MTProto check to Telegram]
    UI[Portable exe]
  end
  TG --> GA
  LISTS --> GA
  GA --> JSON
  JSON --> EXE
  EXE --> GDOC
  JSON -->|GitHub raw| DL
  JSON -->|jsDelivr| DL
  DL --> CHK
  CHK --> UI
  UI -->|backup proxies| DL
```

**Stage 1 — collector.** Every 2 hours, GitHub Actions fetches the sources, deduplicates entries, runs a TCP check and a real MTProto check to Telegram from GitHub-hosted runners, and commits `proxies.json` with only records that passed both. It does not update the Google Doc. The collector’s result is not a substitute for a local ISP check.

**Publisher.** Every 2 hours, Windows Task Scheduler on an always-on office Windows 10 VM starts `CheckingProxy.exe --publish` with no window. The VM sits on the company’s local server and uses the same Russian ISP as staff. The process downloads `proxies.json`, runs real MTProto checks through that ISP, and rewrites a shared Google Doc. Load is light, so the VM can still be used for ordinary work.

**Stage 2 — app.** The portable exe downloads `proxies.json` in this order: GitHub raw, then the jsDelivr mirror, then through a proxy from the app’s backup list. If `generated_at` is unchanged since the last successful download, the app tells the user that there are no new proxies yet and when the next collector run is due, then still re-checks the current list locally. It verifies each proxy on the local PC with a real MTProto connection to Telegram, keeps a stable list and a backup list, and copies all locally working links to the clipboard.

### Sources (verified 7 December 2026)

All of the sources below published MTProto proxies. No fresh machine-readable SOCKS5 list for Telegram was found during that check.

Telegram channels, read through the public web view `https://t.me/s/<name>` (about 20 latest posts on the page):

- https://t.me/ProxyMTProto
- https://t.me/TProxyRU

Direct, script-friendly lists:

- https://github.com/0xRadikal/Free-Telegram-Proxy
- https://tgmtproxy.github.io/mtproxy/proxies.txt
- https://raw.githubusercontent.com/tgproxypink/telegram-proxy-list/main/proxies.txt

Source sizes change over time, so this project does not treat any snapshot count as a product metric. Some addresses appear in more than one list; the collector must deduplicate them.

## Features

### Collector (planned)

- Runs every 2 hours
- Collection from the five sources above
- Deduplication by `server` + `port` + `secret`
- TCP check, then a real MTProto check to Telegram (from runners abroad)
- Publishes `proxies.json` with only `tcp_ok: true` and `mtproto_ok: true` entries, including a top-level `generated_at` timestamp in ISO 8601 UTC
- Does not write the Google Doc and needs no Google credentials

### Shared Google Doc and `--publish` mode (planned)

For employees who do not have a PC at hand, the same Windows app can run headless on an office Windows 10 VM:

```
CheckingProxy.exe --publish
```

Windows Task Scheduler starts this every 2 hours, with no window. The VM is always on, sits on the company’s local server, and uses the same Russian ISP as staff. Load is light.

On each run the publisher downloads `proxies.json`, checks proxies with a real MTProto connection to Telegram through that ISP, and, if it found working links, rewrites a shared Google Doc:

- The document URL stays the same, so a once-shared link keeps working.
- The first line is an update stamp in Yekaterinburg time.
- Below it are up to 20 `https://t.me/proxy?server=…&port=…&secret=…` links, one per paragraph.
- Proxies that passed the local MTProto check in two consecutive runs are preferred. If fewer than 20 qualify, the list is filled with proxies that work in the current run. If more than 20 qualify, the 20 fastest of the selected set are used.

If the publisher finds no working links, it leaves the previous document unchanged. If the VM is off, the document is simply not updated; the stamp line shows that the list is stale.

Write access uses a Google Cloud service account with editor rights on that document. The service account key is stored only on the VM, for example next to the exe in a protected folder. It is never committed to this repository and is not stored in GitHub Secrets.

Links in the document are verified on one Russian ISP. Other ISPs may still differ, but with 20 links it is very likely that some will work.

### Windows app (planned)

- Portable single `.exe`, no installer, no extra runtimes to install; runs from a folder or a USB drive
- Compatible with Windows 7, 8, and 10
- Window title: **Checking the proxy for Telegram**; custom icon; dark grey metallic look with rounded corners (CustomTkinter)
- Two large buttons:
  1. **«Загрузить и проверить прокси»** — download proxies from GitHub and check them immediately
  2. **«Скопировать рабочие прокси в Буфер обмена»** — disabled while a check is running; enabled with green label text when the check finishes and at least one proxy works
- Progress text: «Проверено N из M»
- Success message: «Прокси проверены. Рабочие можно скопировать в буфер обмена.»
- If no proxy works: the copy button stays disabled, message «Рабочих прокси не найдено. Попробуйте проверить позже.»
- If the downloaded `generated_at` equals the previous one: «Новых прокси пока нет. Следующее обновление около ЧЧ:ММ» (`generated_at` plus 2 hours, shown in the PC’s local time). The app still re-checks the current list locally.
- Copies **all** working proxies, one `https://t.me/proxy?server=…&port=…&secret=…` link per line
- Leaves each secret in the form received from the source (hex or base64); Telegram accepts both
- A proxy is working only if a real MTProto connection to Telegram succeeds through it on this PC
- Checks run in parallel; a rough estimate is about 1–3 minutes for 800–900 proxies
- Local per-ISP checking
- Local store of stable proxies and a backup list used by the app itself
- Built-in starter set of proxies
- Download fallback: GitHub raw → jsDelivr → via a backup proxy

### Local storage

Data lives in a `data` folder next to the exe. If that folder is not writable (for example a write-protected USB drive or a Program Files install), the app uses `%LOCALAPPDATA%\CheckingProxy\`.

The working folder always contains exactly three files, together under about 1 MB:

- `proxies.json` — the last successfully downloaded list
- `stable.json` — proxies that have proven stable on this PC
- `backup.json` — the backup list the app uses for its own network access

Each download of `proxies.json` is replaced carefully: the new file is written to a temporary path, validated, and only then swapped in. The new `generated_at` is compared with the previous file before the swap. If the download fails or the file is invalid, the previous copy is kept and used for the check. `stable.json` and `backup.json` are updated in place from local check results only; a download never touches them.

Rules for those lists:

- A proxy enters the stable list after 3 successful local checks on this PC.
- The backup list holds the 50 fastest entries from the stable list.
- An entry is removed after 7 days without a successful check.
- Each list is capped at 200 entries.

## `proxies.json` specification

This schema is the agreed contract between the collector and the app (7 December 2026, refined the same day when the collector’s MTProto check was added). It may later be extended with backward-compatible fields.

The collector publishes only entries that passed both its TCP check and its real MTProto check. The uniqueness key is `server` + `port` + `secret`. If the same triple appears in several sources, `source` lists every name, comma-separated. The secret is copied as received, not transcoded between hex and base64.

The top-level `generated_at` field is the file’s production time in ISO 8601 UTC. The app uses it to detect whether a newly downloaded list is actually new.

```json
{
  "generated_at": "2026-12-07T06:00:00+00:00",
  "proxies": [
    {
      "server": "cdn.example.com",
      "port": 443,
      "secret": "ee0123abcd",
      "source": "ProxyMTProto",
      "link": "https://t.me/proxy?server=cdn.example.com&port=443&secret=ee0123abcd",
      "last_checked": "2026-12-07T06:00:00+00:00",
      "tcp_ok": true,
      "mtproto_ok": true
    }
  ]
}
```

Example values are illustrative.

| Field | Meaning |
| --- | --- |
| `generated_at` | UTC time when the file was produced, ISO 8601 |
| `proxies[].server` | Proxy host or IP |
| `proxies[].port` | Proxy port |
| `proxies[].secret` | MTProto secret, unchanged from the source |
| `proxies[].source` | Origin list or channel name(s) |
| `proxies[].link` | Ready-to-use `https://t.me/proxy?…` URL |
| `proxies[].last_checked` | UTC time of the collector’s checks |
| `proxies[].tcp_ok` | Result of the collector’s TCP check |
| `proxies[].mtproto_ok` | Result of the collector’s MTProto check to Telegram |

A successful collector check is **not** proof that Telegram will work through the proxy on a company PC. The Windows app is the authority for “works on this PC.”

## Roadmap

Specification was completed on 7 December 2026. The items below are **planned**. No implementation dates are set.

| Stage | Status | Description |
| --- | --- | --- |
| Specification | done | Architecture, `proxies.json` format, UI, storage, schedule, Google Doc publisher, and list rules agreed on 7 December 2026 |
| Repository bootstrap | planned | Public repo, license, README, and agreed file format |
| Stage 1 — collector | planned | GitHub Actions every 2 hours: ingest, dedup, TCP and MTProto checks, published `proxies.json` only |
| Stage 2 — Windows app | planned | Portable exe for Windows 7/8/10 with the agreed UI, a local Telegram check, and headless `--publish` mode |
| Office publisher | planned | Install the exe on the office Windows 10 VM, schedule `--publish`, keep the Google service account key only on that machine |
| On-site verification | planned | Tests on company PCs across ISPs and Windows versions, then refinements |

GitHub Actions limits that the collector design already accounts for:

- A job may run for at most 6 hours; a collection pass with MTProto checks will take longer than a TCP-only run, but should still finish well under the cap.
- Scheduled runs can start 5–15 minutes late.
- Scheduled workflows in a public repository are disabled after 60 days with no repository activity; collector commits count as activity.
- Public repositories get Actions minutes at no charge.
- Runners are located outside the company’s networks, so their check does not reflect Russian ISPs.

## Tech stack

The agreed stack for the app is **Python 3.8 + CustomTkinter + PyInstaller**, producing a single exe for Windows 7, 8, and 10. Python 3.8 is the last official CPython branch that supports Windows 7. CustomTkinter sits on tkinter and provides rounded corners and the dark grey metallic look. The chosen CustomTkinter version must support Python 3.8, and the exe must be built and verified on Windows 7, not only on Windows 10.

The collector can run a newer Python on GitHub-hosted Ubuntu runners; shared parsing and schema code should stay reusable.

Python 3.8 no longer receives security updates, which is a known trade-off for Windows 7 compatibility on an internal tool. Some Windows 7 machines may need OS updates and, depending on the build, the Visual C++ redistributable.

A Go 1.20 alternative was considered and not chosen.

## Decisions (7 December 2026)

1. The `proxies.json` format is accepted; published entries must pass the collector’s checks. After the same-day refinement, that means both TCP (`tcp_ok: true`) and MTProto (`mtproto_ok: true`).
2. Stack: Python 3.8 + CustomTkinter + PyInstaller (single exe, Windows 7/8/10).
3. End-of-check message: «Прокси проверены. Рабочие можно скопировать в буфер обмена.»
4. In the app, a working proxy is one that provides a real MTProto connection to Telegram, not merely an open TCP port. Checks run in parallel; a rough estimate is 1–3 minutes for 800–900 proxies.
5. Stable list: after 3 successful local checks. Backup list: the 50 fastest stable proxies. An entry is removed after 7 days without a successful check. Maximum 200 entries per list.
6. If no proxy works, the copy button stays disabled and the app shows «Рабочих прокси не найдено. Попробуйте проверить позже.»
7. The repository is public: `bloodgreedy-sys/Checking-the-proxy-for-Telegram`.
8. First release includes the window title «Checking the proxy for Telegram», a custom icon, and a dark grey metallic look with rounded corners.
9. The GitHub Actions collector runs every 2 hours and publishes only `proxies.json`. The office-VM publisher also runs every 2 hours and updates the shared Google Doc.
10. The collector performs a real MTProto check to Telegram in addition to TCP. That check runs from GitHub’s servers abroad and does not replace the app’s local check or the office-VM check.
11. For staff without a PC, the same app on an office Windows 10 VM runs `CheckingProxy.exe --publish` and rewrites a shared Google Doc: an update line in Yekaterinburg time, then up to 20 working links, one per paragraph. Proxies that passed the local MTProto check in two consecutive runs are preferred; if fewer than 20 qualify, currently working ones fill the gap. If none work, the previous list is kept. If the VM is off, the document is not updated. The Google service account key stays only on that VM.
12. If «Загрузить и проверить прокси» downloads a file whose `generated_at` is unchanged, the app shows «Новых прокси пока нет. Следующее обновление около ЧЧ:ММ» (`generated_at` plus 2 hours, local time) and still re-checks the current list.

## Development with Grok

This project is being specified and will be implemented with Grok: architecture discussions, the repository documentation, and the forthcoming collector and Windows app. The product itself does not call the Grok API; Grok is used as the development assistant.

## License

This project is licensed under the [MIT License](LICENSE). Copyright (c) 2026 Oleg Krasnikov.

## Disclaimer

The collector republishes publicly available proxy addresses. Those proxies are third-party services. They can disappear without notice and may log client IP addresses. Telegram traffic is encrypted toward the proxy, but the proxy operator can see the client’s IP. This project provides no uptime, privacy, or suitability guarantee.
