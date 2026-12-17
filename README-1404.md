# FW 14.04 - one-button HEN (GoldHEN / PS4HEN / nexHEN, your pick)

Press **JB** on the console. That is the whole operating procedure.

    python serve_1404.py

then on the PS4 browser open `http://<this-pc>:1992/index.html`, wait for the
button to say **JB**, and press it.

`--port N` runs it beside `serve_zrm.py` instead of fighting it for 1992.

## What the button actually does

Nothing new in the wiring. It is the session of **2026-12-05** turned into
a button: the same seven commands, in the same order, with the same gates,
and the gate text is checked against **the console's own answer** rather
than assumed from the absence of an error. Steps 3-7 load whichever
payload the page picker selected before JB (default **GoldHEN**):
GoldHEN (`patches/goldhen_1404.bin`, lf-za1/op1 - "[GoldHEN]
Installing GoldHEN in Kernel..."), PS4HEN
(`patches/hen_1404_v2.bin` - "HEN 2.2.0 BETA" build 0918-regmgr, NOT
GoldHEN), or nexHEN (`payload.bin` - official nexHEN-PS4.bin v1.10).
The choice travels as `/jb?payload=<id>`; the server prepends
`window.__HEN_CHOICE` to the loader, which carries each blob's own
measured allowlist under the same id. Same `H4` calls, same gates;
PS4HEN ran end-to-end on 2026-12-17, GoldHEN and nexHEN
behind this loader have not driven a real run yet.

| # | step | sent | gate the answer must contain |
|---|------|------|------------------------------|
| 1 | kernel chain + .text patches | `stages/01_fire_bh.js` | `"JLE":true` and `"bad":0,"sy_call":true` |
| 2 | safe-exit gate | a one-line read of `window.__SR_SAFE` | `"verdict":"SAFE-TO-DIE"` |
| 3 | payload loader (chosen) | `stages/02_hen_def.js` | `H4 ready` |
| 4 | payload allowlist | `H4.load()` | `"passed":true` |
| 5 | map RWX + copy | `H4.mapit()` | `"spotBad":0` |
| 6 | byte read-back | `H4.check()` | `"ready":true` |
| 7 | launch | `H4.go('LAUNCH')` | `"started":true` |

**A failed gate stops the run.** Verified by injection, not by reading the
code: forcing step 2 to answer wrong leaves the transcript at

    step 2 (safe-exit gate): the console's answer does not contain '"safe":true'
    -- stopping before the next step

and steps 3-7 are never sent, so the loader is never even defined. The happy
path was verified the same way: all 7 gates present, `JB-DONE`, and a second
press refused with `already done`.

## Why it is wired through the server and not into the bootstrap

`chain_afunix.js` here is the **byte-identical** copy that ran the 14.04 chain
on hardware. It long-polls `GET /cmd`, evals what it gets with the exploit
primitive in scope, and POSTs the answer to `/result` - and `/cmd` already
refuses to hand out a second command while one is in flight. So a run is just
"push a stage, wait for its result, check its gate, push the next", which the
server does in `jb_thread()`.

The 14.02 package did this differently: its `chain_afunix.js` carries a
`window.__RUN` hook that fetches `/auto1400.js`. **That hook does not exist in
the 14.04 bootstrap**, and the standing rule here is *never reimplement the
bootstrap*. Driving it from the server needs no edit to it at all.

The button arms only once `GET /jbstat` reports `page_alive` - i.e. once the
console's own REPL is long-polling `/cmd`. Arming on anything else would queue
work that nothing is listening for.

## Step 1, the part that was hard

The post-HEN panic `failed to free DMEM: 2` is fixed by **two bytes** in
kernel `.text`, carried as the 25th entry of the kexec patch table:

    rva 0x427df0   (VA 0xffffffff82627df0)
      stock : 0f 8e 2d 01 00 00    jle  82627F23
      patch : 90 e9 2d 01 00 00    nop ; jmp 82627F23

The displacement is untouched: a `jcc rel32` is 6 bytes and a `jmp rel32` is
5, so a `90` in front leaves the jump ending at the same address the `jcc` did
and it resolves to the same target. Taking it unconditionally skips **only**
the blockpool destructor's DMEM release walk - `82627F23` onward is still the
complete teardown (`mtx_lock`, `LIST_REMOVE` with both sanity checks,
`dec dword_FFFFFFFF844CD270[idx]`, `mtx_unlock`, `free(pool)`). Cost: DMEM
blocks leak until reboot.

If that patch ever fails to verify, step 1 falls back to pinning `f_count` at
`struct file + 0x28` on each open pool, which needs no page-table walk because
`struct file` is a UMA object. Offsets are measured from `finit` (`822C5680`)
and `blockpool_create` (`82628050`), not assumed.

## Contents

| file | bytes | sha256 (first 16) | origin |
|------|-------|-------------------|--------|
| `index.html` / `h.html` | 22559 | `ecca1b58a8805f3` | Insomnia Webkit 14.04; ES5 only; manifest=`cache.appcache`; GitHub Pages-safe (JB controls disabled off-localhost, payload sender works). Full-screen log + side payload-sender panel (Tools+Custom; sends .bin to 127.0.0.1:9090 / .elf to 127.0.0.1:9021; uses local payloads bins + ps4debug). primattempts=6; shows red "Restart your console" if no progress for 3 min. |
| `cache.appcache` | 898 | `local` | AppCache manifest for offline caching; lists index/h, chain/core/mem/int64/offsets/rpc worker, kexec, stages, payload bins. Rebuild hashes with `python serve_1404.py --bump`. |
| `chain_afunix.js` | 1239689 | `6382c9490bea8a58` | verbatim from `zrm`, ran on 14.04 |
| `int64.js` | 2787 | `a79a3334a3f2c75b` | verbatim |
| `mem.js` | 28202 | `4a1b688e8061372b` | verbatim |
| `rpc_worker.js` | 6534 | `b3b0e3ee54284764` | verbatim |
| `stages/01_fire_bh.js` | 242044 | `c017fc8d9f6e13cc` | fire BH, as it ran (+ Dec-17 Pass-2/KX/safe-release fixes) |
| `stages/02_hen_def.js` | 15970 | `c05b91a441104533` | the H4 loader; all three payload allowlists, selected by `window.__HEN_CHOICE` |
| `payload.bin` | 1730928 | `0fc404c5ab432fc5` | nexHEN-PS4.bin v1.10 - fetched when nexhen is chosen |
| `patches/goldhen_1404.bin` | 324984 | `7d5985ae6ffd22d6` | the GoldHEN blob - fetched when goldhen is chosen (default); source [lf-za1/op1](https://github.com/lf-za1/op1/blob/main/bin/goldhen_1404.bin) (local copy verified byte-identical 2026-12-17) |
| `patches/hen_1404_v2.bin` | 574464 | `15bcd0bb546e2164` | PS4HEN blob (custom 14.04 HEN build, "HEN 2.2.0 BETA" 0918-regmgr - NOT GoldHEN) - fetched when ps4hen is chosen (hen is an alias); source [saudid0s/1404hen](https://github.com/saudid0s/1404hen/blob/main/patches/hen_1404_v2.bin) |
| `serve_1404.py` | 34903 | `9553ad6d405e9b` | `serve_zrm.py` + `/jb?payload=` + `/jbstat` |

Rows for files the payload-picker touched (page, loader, server) were
re-measured on 2026-12-17 against the files on disk.

Each blob's full sha256 is in its `PROFILES` entry in
`stages/02_hen_def.js` (goldhen `7d5985ae…991870`, hen
`15bcd0bb…37210fe`, nexhen `0fc404c5…eee9aa`), and `H4.load()` refuses
to proceed unless the CHOSEN profile's structural gates pass on the
fetched blob: exact size, head bytes, entry (with its first bytes
where it has a header jmp), chunk count, byte-sum, and that blob's
identity strings at their measured offsets. A mismatch fails closed
under the chosen id - it never falls through to another payload.
Re-measuring after an update is covered below.

## Touching a payload blob (updating one profile)

To update a blob: replace its file, then re-measure that profile in
`stages/02_hen_def.js` and update, in one edit: its `PROFILES` entry
(`bytes`, `sha`, `sum` = sum of all bytes mod 2^32, `entry`, `size`
if the mapping must grow, and the chunk count
`ceil(bytes / 0x10000)`) and its gates branch in `H.load()` (head
bytes, entry code, string offsets). Until then its gates fail
closed - `H4.load()` answers `"passed":false` and `H4.mapit()`
refuses - which is intended: an unmeasured blob must not be mapped.
The other two profiles are untouched by the update.

Two more things when touching it:

- Mapping sizes are per profile (`size` in `PROFILES`: 2 MiB for
  goldhen/hen, 4 MiB for nexhen). If a future blob outgrows its map
  (plus `H.check()`'s 0x4000 read-back slack), raise `H.size` or the
  copy will overrun the map.
- Keep `h1=1` in the page query (`index.html`). Under `H1_SAFE` the
  bootstrap fetches neither `payload.bin` nor the kpatch blob, so H4
  is the only fetcher/launcher. Without `h1=1` the bootstrap's own
  stage 10 would also launch `payload.bin` - a double launch.

## Operating notes, learned the hard way

- **Pick the payload before JB.** The radio choice locks at press and
  travels as `/jb?payload=<id>`. Switching payloads means a fresh
  press (restart the server if JB already ran - it refuses a second
  run), and cold-boot rules below still apply between attempts.
- **Cold boot between attempts.** A repeat press in the same boot is now
  recognised as already-patched (stock-or-patched walk, idempotent writes)
  instead of failing the stock check, but it is still degraded: DMEM leaked
  by the previous fire shrinks the free-block runs (measured 1661 -> 1013
  blocks over three same-boot presses on 2026-12-17), the cred gate sees a
  cred it does not recognise and takes the no-write branch, and pools kept
  open by the previous process stay open. Cold boot between attempts.
- **Do not Refresh and do not go Back.** Reloading a page that is driving the
  exploit kills it.
- The chosen payload takes over SceShellUI itself, so the screen blinks
  and this page closes. That is step 7 succeeding, not a crash.
- Nothing on the console is deleted: `/data/hen`, `hen.ini`, plugins and
  settings are left as they are.
- The run leaks DMEM blocks and some VA until reboot. Harmless in a HEN
  session.

## What is NOT claimed here

The button itself has been exercised against a **fake console** (both the
happy path and a forced gate failure), not yet against the PS4. Steps 1-2
and the `H4` call sequence of steps 3-7 are exactly what succeeded on
hardware on 2026-12-05, and this loader launching `hen_1404_v2.bin`
(the PS4HEN build) ran on hardware via the zrm stages on
2026-12-16 and end-to-end on 2026-12-17. `goldhen_1404.bin` and
`payload.bin` (nexHEN) behind `H4.load()` have not driven a real run
yet; the picker itself is verified offline (all three allowlists
pass against their blobs, a mismatched blob fails closed) and at
the HTTP layer, not yet by a three-way hardware run.
