# AGENTS.md

## Work tracking in GitHub Issues (HARD RULE)

GitHub Issues are the **source of truth** for what is planned, running and
finished in this repo. No AI session works without a tracked issue. Helper
(stdlib + `gh`): `GT="python3 $HOME/gitRepos/repo-settings/tools/gh_track.py"`;
protocol and stats reference: `~/gitRepos/repo-settings/docs/ISSUE-TRACKING.md`.

**Once per machine and developer (also Ewa):** make sure the helper exists
(`gh repo clone kamkry-zz/repo-settings ~/gitRepos/repo-settings` if missing), run `$GT doctor`, and when it
reports gaps run `$GT install` (hooks plus a status line that quietly records your own `/usage` numbers), then
restart the session. Usage estimates then calibrate themselves per person and seat after a few sessions; if
`doctor` says the seat delivers no `rate_limits`, use `$GT calibrate-window` with `/usage` by hand.

1. **Start:** `$GT status` (also lists UNTRACKED issues: `$GT adopt N --model … --effort …`);
   continue the matching issue or create one:
   `$GT open --title … --kind feature|fix|chore|experiment|task --model <id> --effort <level> [--repos other-repo,…]`
   (`--epic` for a parent, `--parent N` for a child = native GitHub sub-issue). Bot PRs (Renovate) are exempt.
   `open`/`adopt` post a 💡 suggested model/effort with estimated tokens and usage share:
   start with it, or log the deviation via `model … --reason`.
   **Titles are `[type] [repo, repo…] text`** — the second bracket lists every repo the work touches
   (this repo first; `open` adds it, `--repos` adds more, `retitle N --repos a,b` fixes it later;
   `[all repos]` for work touching every repo). `adopt` and `audit` enforce it.
2. **Model / effort:** recorded at `open`; on every switch run
   `$GT model N --model <id> --effort <level> --reason "…"`.
3. **Branches:** `<kind>/<N>-slug` (`$GT branch N slug --prefix feat|fix|chore|exp [--worktree]`);
   with that name `$GT` infers N and pushes / `gh pr create` are blocked by the hook until it has one.
   PR descriptions say `Refs #N` (CI check `issue-link`); use `Part of #N` when several PRs
   share one issue (it never auto-closes).
4. **Parallel work:** each extra session or worktree runs `$GT session N --branch <b> --role <what>`
   (adds the `parallel` label). Several sessions never share one branch.
5. **Milestones:** `$GT milestone N "…"` at plan agreed, first green tests, PR opened,
   CI result, hand-off. It refreshes token, CI and delivery stats in the issue's summary table.
6. **CI:** GitHub Actions runs are collected automatically per branch/PR. Wrap local
   gates: `$GT run N --label local-ci -- <command>` (records time and exit code).
7. **Artifacts:** every deliverable (Claude Design, Docs, Artifact, diagram, screenshot,
   report) goes in with `$GT artifact N --title … (--file PATH | --url URL) [--source-url URL]`;
   text and images are embedded, anything else is linked.
8. **References:** `$GT ref N --kind decision|incident|deploy|doc --text … [--url …]` for design
   decisions, `TROUBLESHOOTING` entries, deploy outcomes (ArgoCD sync/health).
9. **Link & close:** commits/PRs say `Refs #N`; the `issue-close` workflow closes the issue on merge
   (epics never, openspec issues only once the change is archived); `$GT link N --pr P` (or `--commit SHA` for a
   direct landing). After finished work, `$GT calibrate N --weekly-pct X` with the `/usage`
   delta makes the usage estimates real. Finish with `$GT refresh N --final` then `$GT close N` — it refuses while a
   PR is open or the openspec change is unarchived.
10. **openspec** (if `openspec/` exists): one issue per change — `$GT open … --openspec <name>`
   *before* writing the proposal; `$GT adopt-openspec --model … --effort …` backfills active
   changes. Archive the change, merge the PR, then close the issue.
11. **Plain `gh` fallback** if the helper is missing: keep the same data by hand (model/effort
   table, CI stats, links) in one comment; never skip the issue. Weekly `digest`/`audit` (repo-settings workflow) flags stale
   issues, branches without an issue and openspec changes without one.

## Repository layout

- The repo is a collection of self-contained experiments under `experiments/<name>/`.
- `experiments/pico-1-w-led-blink/` — Pico W onboard LED blink; verifies the board, firmware and host tooling.
- `experiments/pico-2-w-epaper-dashboard/` — 4.2-inch red/black/white e-paper dashboard, local panel docs and a capability demo.
- Each experiment owns its `main.py`, `README.md`, `docs/`, `requirements.txt`, `.gitignore`, `backups/`, and its own OpenSpec root at `openspec/`. Do not share code or tooling state between experiments.

## OpenSpec

- There is **no repository-root `openspec/`**. Each experiment has its own root.
- Run every OpenSpec command from the experiment directory:

  ```sh
  cd experiments/pico-2-w-epaper-dashboard
  openspec status --change pico-2-w-epaper-dashboard --json
  openspec validate pico-2-w-epaper-dashboard --strict
  ```

  The same rule applies to `pico-1-w-led-blink`; replace the directory and
  change name.

- Implementation edits belong inside that experiment directory. Root `AGENTS.md` is the only repo-level guidance file.

## Hardware

- Dashboard board (since 2026-11-11): Raspberry Pi **Pico 2 WH** (RP2350), MicroPython **1.29.0**, custom build with the dashboard `lib/` frozen into flash (`experiments/pico-2-w-epaper-dashboard/firmware/`); stock rollback UF2 in that experiment's `backups/`. Flash with `firmware/flash.sh` (copies with `cp -X` to the `RP2350` drive; plain `cp` fails on macOS). The old **Pico W** (RP2040, MicroPython 1.23.0 dashboard firmware) is a cold spare; `pico-1-w-led-blink` still targets the Pico W. The RP2350 watchdog block is at `0x400D8000`; the RP2040 address `0x40058000` is the RP2350 USB PLL.
- Serial port: verify with `.venv/bin/mpremote connect list` rather than assuming it (Pico 2 W USB serial `7a6d2bd196893ede`, Pico W `e661ac886364c323`). With both boards connected, `flash.sh`/`deploy.sh` require `PORT=`. A new Pico on Apple silicon needs the macOS "Allow accessory" prompt before its serial port appears.
- The USB descriptor `Board in FS mode` means **USB Full Speed**, not a mounted filesystem. The board exposes a CDC serial port only; there is no drag-and-drop volume unless it is rebooted into BOOTSEL mode.
- The onboard LED is wired to `WL_GPIO0` on the CYW43439, not `GP25`. Use `machine.Pin("LED", machine.Pin.OUT)`; `Pin(25)` does not control it.
- E-paper panel: Waveshare **Pico-ePaper-4.2-B**, 400×300, red/black/white; the connected unit is the **older revision** (`0x2F` probe = `0xFF`), not the V2/SSD1683 module. Full refresh only; measured 15.8–23.2 s; no true grayscale. Pins: DIN GP11, CLK GP10, CS GP9, DC GP8, RST GP12, BUSY GP13; user switches KEY0/GP15, KEY1/GP17 (active low). The panel has **no touch controller**. The two side-actuated switches on the left PCB edge are verified: KEY0 = previous page, KEY1 = next page. Tapping the printed `<`/`>` markers does nothing.
- Wi-Fi for the dashboard: dedicated **`krys_dom_IoT`** only, 2.4 GHz/WPA2, no fallback. Pico 2 W: DHCP reserves `192.168.4.52` for MAC `98:fe:54:1a:80:d7`, DNS `raspberry-pi-pico-2-wh-02.iot` (Terraform `pfsense-router`). Pico W spare: `192.168.4.51`, `28:cd:c1:0d:34:f0`, `raspberry-pi-pico-1-w-01.iot`. Wi-Fi password lives only in gitignored `secrets.py`.

## Board state and safety

- Since 2026-11-08 the board runs the **installed e-paper dashboard** (`:main.py` shim + `lib/*.mpy`, `config.mpy`, `secrets.py`, `certs/`). It autostarts on power-up with an armed hardware watchdog. Backups (gitignored, do not delete): the original 22 KB timetable at `experiments/pico-1-w-led-blink/backups/pico-w-main.py`; earlier `:main.py` files and the old board `/lib` (~600 KB of unused Adafruit/CPython packages, removed because flash was full) under `experiments/pico-2-w-epaper-dashboard/backups/`.
- **Any `mpremote` connection interrupts the dashboard**: its Ctrl-C makes the app write `/maint` and reboot into one maintenance boot (REPL, no app, no watchdog). The first command then fails with "Device not configured"; rerun it. Holding KEY0 at power-up does the same. Reset or power-cycle to resume. Check a running board over the network instead: `curl http://raspberry-pi-pico-2-wh-02.iot:9100/healthz` (and `/metrics`).
- **OTA (since 2026-11-11)**: app code (`config.mpy` + `lib/*.mpy`) updates over the air from the krysdom-api `iot-registry` OTA registry. `tools/ota_publish.py --upload` publishes a signed bundle that every board installs automatically, so **publishing is deploying** (only when the user asks). Boards run an OTA slot from `/.ota/a|b` on top of the frozen factory image; `otaboot`/`ota` are frozen-only. KEY1 at power-up = factory boot. MicroPython/frozen-module changes still need `firmware/build.sh` + `firmware/flash.sh` over USB.
- Deploy only when the user asks, and only with `tools/deploy.sh` from the dashboard directory (enters maintenance mode, backs up and verifies `:main.py`, builds `.mpy` with mpy-cross 1.29.0 (pinned in `requirements.txt`, checked by `tools/build.py`), copies `build/`, tagged reset). Restore a backup with `mpremote fs cp <backup> :main.py` from a maintenance boot plus a reset.
- For host runs without installing, use the precompiled tree; it writes nothing to the board except `/weather.json`:

  ```sh
  .venv/bin/python tools/build.py
  .venv/bin/mpremote mount build run build/main.py
  ```

  Source runs (`mount . run main.py`) compile ~100 KB on the board and can hit MemoryError. `lib/app.py` allocates the canvas before every other import; do not move that order without checking the heap. Dashboard `lib/` changes need `firmware/build.sh` + `firmware/flash.sh` (frozen modules win over `/lib`); `tools/deploy.sh` then copies only config, secrets, certs and the shim. OTLP push is prepared and verified on the frozen firmware but **off by user decision** (`OTLP_ENABLED = False`); weather and the IMGW synoptic map come from the krysdom-api `pogoda-hub` over plain HTTP on the LAN (`http://pogoda-hub.k3s/v1/…`; Open-Meteo is the weather fallback; the map is cached as `/map.bin` on flash). The first boot is ~40–60 s (vendor clear + first frame).
- Serial access is exclusive: never run `mpremote` commands in parallel, including from two agents or tools. A second process fails with "device may be in use by another program".

## Host tooling

- Python 3 plus `mpremote`, installed into an experiment-local `.venv` (gitignored).
- From the experiment directory:

  ```sh
  python3 -m venv .venv
  .venv/bin/pip install -r requirements.txt
  .venv/bin/mpremote mount . run main.py
  ```

  The first experiment is single-file and uses `.venv/bin/mpremote run main.py`.

- Keep `requirements.txt` pinned to the verified `mpremote` version.

## Documentation sources

- Pico-series boards: https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html
- Pico W LED and pinout facts: the same page, "Wireless board layout" section (`WL_GPIO0`).
- MicroPython RP2 quick reference: https://docs.micropython.org/en/latest/rp2/quickref.html
- E-paper module: https://www.waveshare.com/wiki/Pico-ePaper-4.2-B and the curated, locally mirrored docs under `experiments/pico-2-w-epaper-dashboard/docs/`.
- Weather: https://open-meteo.com/ (no key; attribution on screen).
