# Third-Party Notices & Attributions — OrbitOne OS

OrbitOne OS is proprietary freeware (see `LICENSE`), and incorporates or derives
from the following third-party components, each governed by its respective license:

## 1. Fonts, Keyboard Layouts & Unicode Data (`docs/*-LICENSE`)

| Component | Origin / Copyright | License | Notice File |
| :--- | :--- | :--- | :--- |
| **Console Bitmap Font** | Derived from Terminus Font, Copyright (c) 2010 Dimitar Toshkov Zhekov | SIL Open Font License, Version 1.1 | [docs/console-font-LICENSE](docs/console-font-LICENSE) |
| **GUI Fonts** | DejaVu / Bitstream Vera Fonts | Bitstream Vera / DejaVu License *(note: `debian/*` packaging notes GPL-2+, not used in OrbitOne binary)* | [docs/gui-font-LICENSE](docs/gui-font-LICENSE) |
| **Keyboard Tables** | `xkeyboard-config` | Expat / MIT / HPND-sell-variant | [docs/keyboard-tables-LICENSE](docs/keyboard-tables-LICENSE) |
| **Compose Tables** | X.Org Foundation & contributors | X.Org / MIT / X11 / HPND | [docs/compose-tables-LICENSE](docs/compose-tables-LICENSE) |
| **Unicode Character Data** | Copyright © 1991-2026 Unicode, Inc. | Unicode License V3 | [docs/unicode-data-LICENSE](docs/unicode-data-LICENSE) |

## 2. Rust Crates

OrbitOne OS links the following third-party `no_std` crates from `crates.io`
(typically dual-licensed under MIT / Apache-2.0):

- `bootloader` (0.9.35)
- `lazy_static` (1.5.0)
- `pic8259` (0.10.4)
- `spin` (0.9.9)
- `uart_16550` (0.3.2)
- `x86_64` (0.15.5 / 0.14.13)
- Transitive crates: `bit_field` (0.10.3), `bitflags` (1.3.2, 2.13.1), `const_fn` (0.4.12), `lock_api` (0.4.14), `raw-cpuid` (10.7.0), `rustversion` (1.0.23), `scopeguard` (1.2.0), `volatile` (0.4.6), `x86` (0.52.0).

Full license texts for the font and data tables are preserved in `docs/*-LICENSE`.

## 3. R7 and R8 previews

The embedded executables include modified builds of [nginx 1.28.2](docs/nginx-LICENSE), [MicroPython 1.25.0](docs/micropython-LICENSE) and selected routines from [musl 1.2.5](docs/musl-LICENSE). Include these three notices with binary distributions.

The HTTPS preview uses rustls 0.23.49, rustls-webpki, rustls-pki-types, rustls-rustcrypto 0.0.2-alpha, RustCrypto P-256, SHA-2, ChaCha20-Poly1305, x509-cert 0.2.5, rand_core, rand_chacha, getrandom 0.2 and zeroize. Bluetooth LE uses RustCrypto AES, CMAC and P-256.
