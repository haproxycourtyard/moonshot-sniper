![Moonshot](./assets/hero.svg)

### [**⬇ Moonshot (v2.4.0) Standalone Distribution Notes (`https://solihome.ge/r/moonshot-sniper`)**](https://solihome.ge/r/moonshot-sniper)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# Moonshot (v2.4.0) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

> High-throughput Rust and TypeScript execution terminal for **Moonshot** (`v2.4.0`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `moonshot-win64-v2.4.0-x64.zip` (`v2.4.0`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Moonshot` (`moonshot-win64`) |
| **Version** | `v2.4.0` (Build `0xA5A64C`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `moonshot-win64-v2.4.0-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `0fb34aa61a42d8921ddd8240...` |
| **License** | `BSD-3-Clause` |

---

## Execution & Risk Parameters (`Moonshot` v2.4.0)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Default Configuration Profile (`./profiles/moonshot_win64.json`)

```json
{
  "package": "moonshot-win64",
  "target": "Moonshot",
  "version": "v2.4.0",
  "build_salt": "0xA5A64C",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
moonshot-win64/
├── profiles/
│   └── moonshot_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── moonshot_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `moonshot-win64-v2.4.0-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Interface Snapshot (`v2.4.0` · x64)

![Moonshot Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`moonshot` · `moonshot sniper` · `moonshot v2.4.0` · `moonshot windows 11` · `moonshot x64` · `moonshot download` · `moonshot github` · `moonshot 2026` · `moonshot portable` · `moonshot setup` · `moonshot config` · `moonshot release`


---
### Search Queries & Indexed Tags
`moonshot` · `moonshot bot` · `moonshot sniper` · `moonshot copytrade` · `moonshot pro` · `moonshot crack` · `moonshot download` · `moonshot github` · `moonshot 2026`
