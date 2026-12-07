# Architecture

Status: specified on 7 December 2026. This document expands the README for implementers. Nothing here is already built.

## Why two stages, plus a publisher

Checking has to happen on each company PC because internet providers differ and results will differ. Collecting, however, should happen once. If every desktop scraped Telegram channels, the app would need a working proxy before it could even discover proxies.

The collector therefore publishes one file, `proxies.json`, to this GitHub repository. It does not write the Google Doc and needs no Google credentials. The app only downloads and checks `proxies.json`. GitHub is usually reachable without Telegram. When it is not, the app has a documented fallback path.

The collector’s MTProto check runs from GitHub-hosted runners abroad and does not reflect Russian ISPs. The Windows app is the authority for “works on this PC.” The shared Google Doc is filled by the same app, running headless on an office Windows 10 VM that uses the same Russian ISP as staff.

## Stage 1: collector (GitHub Actions)

The collector is a short scheduled job, not a long-running service. It runs **every 2 hours**. That interval covers source collection, TCP and MTProto checks, and the `proxies.json` commit. The Google Doc is updated separately by the office-VM publisher.

GitHub Actions has a 6-hour cap per job. A pass with MTProto checks takes longer than a TCP-only run, but should still finish well under the cap. Public repositories get Actions minutes at no charge. Scheduled workflows can start 5–15 minutes late, and GitHub disables schedules in a public repository after 60 days without activity. Commits produced by the collector itself count as activity.

### Pipeline

1. Fetch the five agreed sources.
2. Parse `https://t.me/proxy?…` and `tg://proxy?…` links, plus structured JSON when a source provides it.
3. Normalize host, port, and secret. Keep the secret in the form the source used (hex or base64). Do not transcode it.
4. Deduplicate by `server` + `port` + `secret`. If the same triple appears in several sources, join the source names in the `source` field, comma-separated.
5. Run a coarse TCP connect from the runner.
6. For addresses that passed TCP, open a real MTProto connection to Telegram from the same runner.
7. Write `proxies.json` with only entries that have `tcp_ok: true` and `mtproto_ok: true`, set top-level `generated_at` to the production time in ISO 8601 UTC, and commit the file when the contents changed. Do not write the Google Doc.

Telegram channel pages at `https://t.me/s/<name>` show about the latest 20 posts. List files are therefore the more complete machine-readable inputs; channels are still included because they were part of the original brief.

### Collector checks

The TCP check is only a first filter. Hosts behind a CDN can accept TCP while the proxy itself is down. The MTProto check confirms that Telegram can be reached through the proxy **from the runner**. That is still not a company-ISP result: a proxy that works from abroad can fail on a Russian provider, and the reverse is less common but possible.

### GitHub Actions constraints already designed for

- Job length under the 6-hour limit, including the heavier MTProto pass
- Tolerance for a late scheduled start
- Collector commits keeping the schedule alive
- No expectation that the runner’s view matches a company ISP
- No Google credentials in the repository or in GitHub Secrets

## Publisher on the office Windows 10 VM

A Windows 10 virtual machine on the company’s local server runs 24/7 and uses the same Russian ISP as staff. Load is light; the machine can still be used for ordinary work.

Every 2 hours, Windows Task Scheduler starts the same portable exe with no window:

```
CheckingProxy.exe --publish
```

The publisher:

1. Downloads `proxies.json` (same fallback path as the interactive app).
2. Checks each proxy with a real MTProto connection to Telegram through the office ISP.
3. If it found at least one working link, fully replaces the shared Google Doc body:
   - First line: «Обновлено: ДД.ММ, ЧЧ:ММ (Екатеринбург)».
   - Then up to 20 `https://t.me/proxy?server=…&port=…&secret=…` links, one per paragraph.
4. Prefers proxies that passed this local MTProto check in two consecutive runs. If fewer than 20 qualify, fills the remainder with proxies that work in the current run. If more than 20 qualify, writes the 20 fastest of the selected set.

If no working links are found, the previous document is left unchanged. If the VM is off, the document is simply not updated; the stamp line shows that the list is stale. The document URL does not change.

Write access is a Google Cloud service account granted editor rights on that document. The service account key is stored only on the VM, for example next to the exe in a protected folder. It must never be committed to this repository and is not stored in GitHub Secrets.

Links in the document are verified on one Russian ISP. Other ISPs may still differ, but with 20 links it is very likely that some will work.

## Stage 2: portable Windows app

One exe, no installer, runnable from a folder or a USB drive, on Windows 7, 8, and 10. Built with Python 3.8, CustomTkinter, and PyInstaller.

### User interface

Window title: **Checking the proxy for Telegram**. The app has its own icon. The look is dark grey metallic with rounded corners.

The window has two large buttons and a progress/status area.

1. **«Загрузить и проверить прокси»** downloads `proxies.json` and starts the local check.
2. **«Скопировать рабочие прокси в Буфер обмена»** stays disabled for the whole check. When the check finishes and at least one proxy works, the button is enabled and its label turns green. If no proxy works, the button stays disabled.

While checking, the app shows «Проверено N из M».

- If the downloaded `generated_at` equals the previous successful download, the app also shows «Новых прокси пока нет. Следующее обновление около ЧЧ:ММ». The clock is `generated_at` plus 2 hours, displayed in the PC’s local time. The local check still runs on the current list.
- If at least one proxy works: «Прокси проверены. Рабочие можно скопировать в буфер обмена.»
- If none work: «Рабочих прокси не найдено. Попробуйте проверить позже.»

The clipboard receives every locally working proxy, one per line:

```
https://t.me/proxy?server=<host>&port=<port>&secret=<secret>
```

The secret is left in the form received from the source.

### Local check

A proxy is working only if the app can open a real MTProto connection to Telegram through it, using this PC’s provider. An open TCP port is not enough, and a successful collector check is not enough either.

Checks run in parallel, with a concurrency limit so weaker Windows 7 machines and strict networks are not overwhelmed. The exact limit is an implementation detail. A rough estimate is about 1–3 minutes for 800–900 proxies; actual time depends on the machine and the network.

### Download fallback

1. GitHub raw of this repository’s `proxies.json`
2. The jsDelivr mirror of the same file
3. The same URLs through a proxy from the app’s backup list

A built-in starter set is compiled into the exe so the first launch can still attempt a proxied download when the local store is empty.

On a successful download the new file is saved to a temporary path, validated for integrity and schema, and compared with the previous `generated_at` before it is swapped in atomically. If the download fails or the payload is invalid, the previous file is kept and used for the check.

### Local data

Data lives in a `data` folder next to the exe. If that folder is not writable, the app uses `%LOCALAPPDATA%\CheckingProxy\`.

The working folder always contains exactly three files, together under about 1 MB:

- `proxies.json` — last successfully downloaded list from the repository
- `stable.json` — stable proxies for this PC
- `backup.json` — backup list used by the app itself

`stable.json` and `backup.json` are updated in place and are never touched by a download.

Rules:

- A proxy enters the stable list after 3 successful local checks on this PC.
- The backup list holds the 50 fastest entries from the stable list.
- An entry is removed 7 days after its last successful check if it has not succeeded again.
- Each list is capped at 200 entries.

The on-disk fields inside `stable.json` and `backup.json` (timestamps, success counts, measured latency) are an implementation detail and are not part of the published `proxies.json` contract.

## `proxies.json` contract

See the [README](../README.md#proxiesjson-specification) for the field list and a full example. The uniqueness key, the “publish only entries with `tcp_ok` and `mtproto_ok`” rule, the top-level `generated_at` field, and the “do not transcode the secret” rule are part of the contract.

`last_checked` is the collector’s check time, not the time of a desktop check. The app stores its own timestamps locally in `stable.json` and `backup.json`.

## Tech stack

Agreed on 7 December 2026.

- **App:** Python 3.8, CustomTkinter, PyInstaller one-file exe, for Windows 7, 8, and 10. Python 3.8 is the last official CPython with Windows 7 support. CustomTkinter provides the rounded corners and dark grey metallic theme. The chosen CustomTkinter release must support Python 3.8, and the exe must be verified on Windows 7. Python 3.8 is end-of-life; this is accepted only to keep Windows 7 working for an internal tool.
- **Collector:** can use a current Python on GitHub-hosted Ubuntu runners. Shared URL parsing and schema code should remain reusable by the app.

A Go 1.20 alternative was considered and not chosen.

## Security and operational notes

- Public proxies can log client IPs. Telegram payloads are encrypted to the proxy; the operator still sees the client address.
- `proxies.json` in a public repository is intentionally public, so the app can download it without credentials.
- The Google Cloud service account key must live only on the office VM, never in the repository tree or in GitHub Secrets.
- The built-in starter set will go stale and must be refreshable in later app builds.
- IPv6-only entries may fail on PCs without IPv6; the collector and the app should record that as a failed local check, not as a crash.
- A full Telegram check is heavier than a TCP connect. Parallelism is required, and the UI must stay responsive while the progress line updates.
