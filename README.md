# CryptoUSB — AES-128 FPGA Hardware Co-Processor (HSM)

A laboratory/evaluation project that implements a **NIST FIPS-197 AES-128**
encryption/decryption engine in Verilog on an **AMD-Xilinx Artix-7 FPGA
(`xc7a35tftg256-1`)**, controlled from a Python/Tkinter host application over
a **115200-baud USB-UART** link. The FPGA does every cipher operation in
hardware; the PC only sends 16-byte blocks and displays the results.

> ⚠️ **Educational / lab prototype — not a certified HSM.** Passing the
> FIPS-197 golden test vector only proves the AES math is correct. It is
> *not* FIPS 140-3 validated, has no tamper protection, no authenticated
> encryption, and the key travels over plaintext UART. See
> [Security & limitations](#security--limitations) before trusting it with
> anything real.

## Features

- **AES-128 encrypt & decrypt in hardware** (10 rounds, FIPS-197), with
  SubBytes / ShiftRows / MixColumns (+ inverses) and a key schedule, all in
  the single source file `CryptoUSB.srcs/sources_1/new/hsm_top_artix7.v`
- **UART protocol** at 115200 baud, 50 MHz system clock, with ACK bytes and
  a 100 ms watchdog so a stalled packet resets cleanly to idle
- **Host GUI** (`hsm_host_app.py`, Tkinter):
  - COM-port scan + connect/disconnect with handshake check
  - Key entry, load the NIST reference key, or generate a random 128-bit key
  - Encrypt/decrypt text (UTF-8, PKCS#7 padded by the host)
  - Encrypt/decrypt arbitrary files (`.enc` output / `restored_` output)
  - One-click **NIST FIPS-197 golden-vector validation**
  - Live telemetry: blocks processed, effective throughput (KB/s), frame log
- **Board peripherals wired up**: 16 slide switches, 16 LEDs, 4-digit
  7-segment display, 16×2 LCD, push-buttons (top button = reset)

## Hardware

| Item | Detail |
|---|---|
| FPGA | Artix-7 `xc7a35tftg256-1` (FTG256 package, speed grade -1) |
| Clock | 50 MHz on pin **N11** (`create_clock` period 20.00 ns in the XDC) |
| USB-UART | TX → PC on **C4**, RX ← PC on **D4**, LVCMOS33, 115200 baud |
| Reset | `pb[0]` (pin K13), synchronised in the top-level module |
| Constraints | `CryptoUSB.srcs/constrs_1/new/EDGE_Artix7_HSM.xdc` (all pins, switches, LEDs, 7-seg, LCD) |

## Repository layout

```
CryptoUSB/
├── .gitignore                     ← keeps personal/generated files out of git
├── README.md                      ← this file
├── requirements.txt               ← Python dependencies (pyserial)
├── hsm_host_app.py                ← PC host application (GUI + UART protocol)
└── CryptoUSB.srcs/
    ├── sources_1/new/
    │   └── hsm_top_artix7.v       ← ALL Verilog: top, AES engine, UART, LCD
    └── constrs_1/new/
        └── EDGE_Artix7_HSM.xdc    ← pin constraints for the board
```

Everything else Vivado creates (`CryptoUSB.xpr`, `.Xil/`, `*.cache/`,
`*.runs/`, `*.hw/`, `*.ip_user_files/`, `*.sim/`, `reports/`, `*.bit`,
`vivado.log/.jou`, `dfx_runtime.txt`) is **generated** and is listed in
`.gitignore` — see [What git tracks](#what-git-tracks--what-it-ignores).

## Software requirements

- **Python 3.10+** (developed/tested on 3.14.5, Windows). Tkinter is part of
  the standard Windows Python install — nothing extra to install for the GUI.
- **pyserial ≥ 3.5** — the only pip dependency (`requirements.txt`).
- **AMD Vivado** (developed with Vivado v2025.2) — only needed to rebuild /
  reprogram the FPGA. Any recent version supporting `xc7a35tftg256-1` works.

## Quick start (host app)

```powershell
# 1. (recommended) create a virtual environment
python -m venv .venv
.venv\Scripts\Activate.ps1

# 2. install the one dependency
pip install -r requirements.txt

# 3. program the FPGA first (next section), then run the GUI
python hsm_host_app.py
```

In the GUI: pick the FPGA's COM port → **Connect Device** (expects a `0x55`
reply) → optionally **Program Key to FPGA** → encrypt/decrypt.

## Build the FPGA (from scratch)

`CryptoUSB.xpr` is intentionally *not* in git: it embeds an absolute local
path and churns on every machine. To recreate the project (~2 minutes):

1. Vivado → **Create Project** → part `xc7a35tftg256-1` (Artix-7, FTG256, -1).
2. **Add Sources** → design sources: `CryptoUSB.srcs/sources_1/new/hsm_top_artix7.v`
   → set top module to `hsm_top_artix7`.
3. **Add Constraints** → `CryptoUSB.srcs/constrs_1/new/EDGE_Artix7_HSM.xdc`.
4. Run **Synthesis**, then **Implementation**, then **Generate Bitstream**.
   The `.bit` lands in `CryptoUSB.runs/impl_1/` (git-ignored — rebuild it
   locally or attach it to a GitHub *Release*, don't commit it).
5. Open **Hardware Manager**, connect the board, program the bitstream.

(If you still have your original local `.xpr`, just open it — step 1–3 are
only needed for a fresh clone.)

## UART protocol

All packets are binary. Every response starts with an ACK byte.

| Command | Host → FPGA | FPGA → Host | Meaning |
|---|---|---|---|
| `0x04` | `04` | `55` | Diagnostic ping / handshake |
| `0x01` | `01 10 <16-byte key>` | `AA` | Program 128-bit cipher key |
| `0x02` | `02 10 <16-byte block>` | `AA <16-byte ciphertext>` | Encrypt one block |
| `0x03` | `03 10 <16-byte block>` | `AA <16-byte plaintext>` | Decrypt one block |

Text and files are PKCS#7-padded to a multiple of 16 bytes by the host
before being sent block-by-block, and unpadded on receipt.

**NIST FIPS-197 golden vector** (used by the GUI's validation button):

```
Key        000102030405060708090A0B0C0D0E0F
Plaintext  00112233445566778899AABBCCDDEEFF
Ciphertext 69C4E0D86A7B0430D8CDB78070B4C55A   ← expected FPGA output
```

## Security & limitations

Read this before encrypting anything you care about:

- **ECB-style block processing.** Each 16-byte block is encrypted
  independently with the same key — no IV, no chaining, no MAC. Identical
  plaintext blocks produce identical ciphertext blocks (patterns leak), and
  tampered ciphertext decrypts silently to garbage. Fine for a lab demo of
  the AES core, wrong for real data.
- **Public default key.** The Verilog resets the key register to the NIST
  example key above, and the GUI defaults to it too. Anyone with this repo
  knows that key — always program your own before use, and remember the key
  lives only in FPGA registers (lost on reset/reprogram).
- **Plaintext key over UART.** `Program Key to FPGA` sends the key in the
  clear over USB serial. Treat the link as trusted/local only.
- **Throughput.** One block per UART round-trip at 115200 baud ⇒ roughly
  11 KB/s theoretical, less in practice. Large files take a long time and
  can hit the FPGA's 100 ms per-packet watchdog if the PC stalls.
- **Not certified.** No FIPS 140-3, no side-channel/timing hardening claims.
  "NIST vector passed" ≠ "validated HSM".

## What git tracks — and what it ignores

Tracked (the actual project):

- `hsm_top_artix7.v`, `EDGE_Artix7_HSM.xdc` — the design
- `hsm_host_app.py` — the host app
- `README.md`, `requirements.txt`, `.gitignore`

Ignored by `.gitignore` (stays on your machine only):

- **Your personal data** — `.env`, keys/secrets/credentials (`*.key`,
  `*.pem`, …), `personal/`, `private/`, `vault/`, encrypted files (`*.enc`,
  `restored_*`), and personal documents dropped in the project root
- **Vivado output** — `*.runs/`, `*.cache/`, `*.hw/`, `*.bit`, `*.dcp`,
  `reports/`, `vivado.log/.jou` (these embed absolute local paths/usernames)
- **`CryptoUSB.xpr`** — machine-specific; recreate it per the build steps
- **Python/OS/IDE junk** — `__pycache__/`, `.venv/`, `.vscode/`, `.idea/`,
  `Thumbs.db`, `.DS_Store`, `*.tmp`, …

First-time setup:

```powershell
git init
git add .
git status --short   # ← eyeball this: only the tracked files above should appear
git commit -m "CryptoUSB: AES-128 Artix-7 co-processor + host app"
```

> `.gitignore` works only for files **not already committed**. If something
> personal ever got committed, untrack it (file stays on disk) with
> `git rm -r --cached <path>` and commit the removal. Check any path with
> `git check-ignore -v <path>`.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| COM port not listed | Board not programmed / USB-UART driver missing; press **Refresh** after plugging in |
| "Handshake Fault" (`0x55` not received) | Wrong port, bitstream not programmed, or baud mismatch — link is fixed at **115200**, DTR/RTS are forced off by the host on purpose |
| Key/text ops time out | FPGA reset mid-transfer (watchdog) or another app holding the COM port; reconnect and retry |
| NIST test fails | Wrong key programmed, or a stale bitstream — reload the NIST key and re-run validation |
| File encryption seems frozen | Normal for big files at 115200 baud (see throughput note); watch the block counter/progress bar |

## License

No license file is included yet — add one (`LICENSE`) before publishing this
repo publicly.
