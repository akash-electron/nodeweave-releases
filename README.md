# NodeWeave releases

**Run jobs, pool RAM and share folders across two, three or more laptops.**

NodeWeave turns your own Macs and Windows PCs into one small cluster. Pair them once, then send jobs to all of them, split GGUF model layers across their RAM, and mount each other’s shared folders as fast drives. Everything travels encrypted over your local network, Thunderbolt cable or private VPN — no cloud account.

This repository holds only the downloadable builds. Source code is private for now.

## Download

Latest: **[Releases](https://github.com/akash-electron/nodeweave-releases/releases/latest)**

| Computer | File | Start |
| --- | --- | --- |
| Mac (Apple silicon or Intel), macOS 13.3 or later | `NodeWeave-macOS.zip` | Unzip, move `NodeWeave.app` to Applications and open it. |
| Windows with Intel or AMD | `NodeWeave-Windows-x64.zip` | Extract all files, then open `NodeWeave.exe` inside the `NodeWeave` folder. |
| Windows on ARM (Snapdragon) | `NodeWeave-Windows-arm64.zip` | Extract all files, then open `NodeWeave.exe` inside the `NodeWeave` folder. |

The macOS build is ad-hoc signed; the Windows builds are not code-signed yet, so SmartScreen may warn — choose **More info → Run anyway**. Keep the `runtime` folder next to `NodeWeave.exe`.

## What it does

- **Pair nearby or over VPN** with a six-digit code on both screens.
- **Three or more laptops** — pair each laptop with the others (or with the one you start jobs from); new jobs spread across every compatible device automatically.
- **Fastest link wins** — every paired laptop keeps its cable, Ethernet, Wi-Fi and VPN addresses. NodeWeave measures them and uses the fastest working route, moving to the next if one stops answering. Plug a Thunderbolt / USB4 cable between two Macs and it is picked up automatically.
- **RAM pool for GGUF models** — turn on **Shared AI** on the laptops lending memory, then run a GGUF job with **Share layers across RAM pool**. Layers spread across the paired laptops; more laptops add capacity for bigger models.
- **Shared folders as drives** — lend a folder under **Pool** and mount it on a paired Mac like a USB drive. No open file-sharing port, no admin password; it uses the same encrypted links.
- **Blender on one computer only** — paired laptops render animation frames with their own CPU and GPU without having Blender. NodeWeave sends them a temporary copy of the official release, checked against blender.org, and deletes it after a day without use.
- **Borrow a Mac** — use a Mac that has nothing installed, through the Remote Login built into macOS (**Pair device → No install**).
- Distributed jobs across Windows and Mac: TypeScript builds, WASM, Blender frames, Ollama and custom tools.
- **In-app updates** — the footer checks this releases page after launch and every 12 hours. When a newer version exists it shows **Update vX available**: **Update now** downloads the right build, verifies it against `SHA256SUMS` (and the macOS signature), installs it in place and restarts NodeWeave automatically. Settings, pairings and shared folders stay. A **Download page** button is there as a fallback.
- **MCP server for Claude and other agents** — included in the app binary over stdio. Register it with `claude mcp add nodeweave -- "/Applications/NodeWeave.app/Contents/MacOS/nodeweave-core" mcp` (Windows: `NodeWeave.exe mcp`) while NodeWeave is open, and an agent can see the cluster, submit and wait for jobs, spread batches across paired laptops, run GGUF layers across the RAM pool, mount drives and check updates.

## Quick start

1. Install NodeWeave on each laptop and open it.
2. **Pair device → Nearby**, pick the other laptop and confirm the six digits on both. Repeat for the third laptop (pair every laptop with the others, or with the main one).
3. **Overview → New job → Cluster check → Run job** to see work arriving on every laptop.
4. Open **Pool** to watch RAM, shared folders and the measured speed of each link.
5. Want a drive? On the lender turn on **Lend this computer’s folder** under **Pool**; on a paired Mac choose **Mount drive** next to that laptop.

Full setup, VPN pairing and troubleshooting notes are in the [NodeWeave README](https://github.com/akash-electron/NodeWeave/blob/main/README.md).

## Releases

- **v0.4.0** — paired laptops render Blender frames without having Blender installed; borrow a Mac with nothing installed over Remote Login; one weak laptop no longer fails a render.
- **v0.3.3** — **Update now** in-app installer: downloads the right release, verifies SHA256SUMS and macOS signature, swaps the app bundle (macOS) or portable folder (Windows) and restarts itself. Fallback Download page.
- **v0.3.2** — **Refresh** button on Overview and Pool, **Reconnect now** on offline laptop cards (re-checks every paired laptop, re-sends discovery and re-measures links), `nodeweave_refresh` MCP tool, and a clearer offline message with last-seen time.
- **v0.3.1** — MCP server built in (20 tools to inspect the cluster, divide jobs across laptops, wait for results, mount drives and check updates) and in-app update check in the footer.
- **v0.3.0** — shared pool: fastest-route links across cable, Ethernet, Wi-Fi and VPN; RAM pool for GGUF layers; shared folders mounted as drives on macOS; Pool page with live link speed.
- **v0.2.0** — private VPN pairing, Full potential hardware controls, custom tools, parallel jobs and live resource meters.

## Check a download

Each release lists its files and `SHA256SUMS`. Verify with `shasum -a 256 NodeWeave-*` on macOS or `certutil -hashfile NodeWeave-Windows-x64.zip SHA256` on Windows.

Built by Electron · Instagram [@dev_electron](https://instagram.com/dev_electron)
