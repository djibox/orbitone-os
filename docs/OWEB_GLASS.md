# Oweb Glass — Navigateur Web Zero-Trust Multi-Plateforme (OrbitOne OS, Windows, macOS, Linux, HarmonyOS)

> **Oweb Glass** porte l’identité et la philosophie Zero-Trust d’**OrbitOne OS** : rapide (< 1 ms), léger (2–8 Mo par onglet), **zéro JavaScript / zéro cookies / zéro traqueur par défaut**, et installable nativement sur **OrbitOne OS**, **Windows**, **macOS**, **Linux** et **HarmonyOS NEXT**.

## Identité Visuelle Officielle — *L’Orbite O1 (Titane & Verre Fumé)*

![Logo officiel Oweb Glass — L'Orbite O1](assets/oweb_logo_o1.png)

- **Symbolique :** l’anneau orbital en titane satiné (**O**web / **O**rbitOne) entoure une sphère en verre fumé obsidienne dans laquelle est gravé au laser le **`1`** d’OrbitOne — un monogramme **« O1 »** sobre, intemporel et immédiatement reconnaissable face à Safari, Edge, Chrome et Firefox.
- **Déclinaisons :** icône vectorielle 20×20 dans le Dock OrbitOne (`Icon::Globe` dans `src/gui/style.rs`), `AppIcon.icns` (macOS), `oweb_logo.png` (Windows/Linux), et `oweb_icon.png` (HarmonyOS `.hap`).

---

## 1. Architecture Unifiée (`crates/oweb-core`)

Le cœur du navigateur repose sur la crate `#![no_std]` partagée **`crates/oweb-core`**, sans aucune dépendance OS :

| Composant | Rôle |
|---|---|
| `url.rs` (`ParsedUrl`) | Politique **HTTPS-First** sur domaines nus, blocage des schémas dangereux (`javascript:`, `data:`, `vbscript:`, `file:`, `blob:`) et des IP obfusquées (octal/hex/entier pur), suppression des traceurs (`utm_*`, `fbclid`, `gclid`). |
| `ssrf.rs` (`is_ssrf_blocked`) | Garde **Anti-SSRF IPv4 + IPv6** bloquant `127/8`, `169.254/16`, `0/8`, multicast, RFC1918 (sauf opt-in `allow_lan`), `::1/128`, `fe80::/10`, `fc00::/7` et les contournements `::ffff:0:0/96` IPv4-mapped. |
| `arena.rs` & `html.rs` (`PageArena`) | DOM plat zéro-copie borné (`MAX_HTTP_BYTES = 256 Kio`, `MAX_NODES = 4096`), sanitisation ANSI/C0/C1, suppression `<script>`, `<style>`, `<svg>`, `<iframe>`. |
| `layout.rs` (`DisplayList`) | Moteur de mise en page mis en cache + **Display List triée (`O(log N)`)** + **Mode Lecture (`680px`)** + **Hit-Testing** rapide des liens. |
| `security.rs` (`SecurityPosture`) | Score Zero-Trust en direct (`0–100 %`) et manifeste de quarantaine (`QuarantineManifest`). |

---

## 2. Intégration dans OrbitOne Glass (`OrbitGlass 3.5`) & OrbitDM

- **Démarrage graphique direct (OrbitDM)** : sur `OrbitOne-Glass-LTS` (après acceptation unique de l’EULA), le système démarre directement sur **OrbitDM** (configuration en 2 étapes du mot de passe `root` >= 12 car. au premier boot, puis connexion directe aux démarrages suivants). Appuyer sur **`Échap`** ou cliquer sur **`Mode Console (Échap)`** bascule vers le shell texte.
- **Lancement d’Oweb Glass** : icône **Globe (`Oweb`)** dans le Dock (`id = 7`, raccourci **`F4`**, recherche Spotlight `web`/`oweb`), fenêtre marquée par le badge non-falsifiable **`[SBX]`**.
- **Fonctionnalités clés :**
  - **Onglets (`MAX_TABS = 8`)** + **Split-View (`Ctrl+\`)** côte à côte.
  - **Omnibar Zero-Trust** avec pilule Score (`ORBIT · 100%`, `TLS 1.3 · 100%`, `HTTP · 60%`, `BLOQUÉ · 0%`).
  - **Mode Lecture (`Lec` / `R`)** et **Inspecteur Zero-Trust (`Ins` / `I`)**.
  - **LAN scopé par onglet (`LAN`)** et **Signets VFS (`*` → `/etc/oweb/bookmarks.conf`)**.
  - **Cockpits internes :** `about:home`, `about:zero-trust`, `about:lan`.
- **TLS 1.3 Client & Quarantaine VFS :** `TlsClientSession` (RFC 8446 X25519 + ChaCha20-Poly1305) et `parse_x509_der_strict` (ASN.1 DER) dans `src/network/tls.rs`, et quarantaine des téléchargements dans `/vfs/quarantine/oweb/<id>/` (`0400`, SHA-256).

---

## 3. Portages Multi-OS (`apps/oweb-desktop` & `apps/oweb-ohos`)

| OS Cible | Application / Pont | TLS & Quarantaine | Packaging |
|---|---|---|---|
| **OrbitOne OS** | Intégré (`src/gui/oweb_glass.rs`) | `tls.rs` + `/vfs/quarantine/oweb/` | `.img` / `.iso` / `.opk` |
| **Windows** | `apps/oweb-desktop` (`winit` + `softbuffer`) | `rustls` + `%LOCALAPPDATA%\OwebGlass\Quarantine` | `oweb-glass-windows-x86_64.exe` (CI `windows-latest` → `releases/oweb/`) |
| **macOS** | `apps/oweb-desktop` (`winit` + `softbuffer`) | `rustls` + `~/Library/Application Support/OwebGlass/Quarantine` | [`releases/oweb/OwebGlass-macOS.dmg`](../releases/oweb/OwebGlass-macOS.dmg) |
| **Linux** | `apps/oweb-desktop` (`winit` + `softbuffer`) | `rustls` + `$XDG_DATA_HOME/oweb-glass/quarantine` | `oweb-glass-linux-x86_64` (CI `ubuntu-latest` → `releases/oweb/`) |
| **HarmonyOS NEXT** | `apps/oweb-ohos` (`cdylib` + `OH_NativeXComponent` + ArkTS `Index.ets`) | `rustls` / Pont NAPI + sandbox `filesDir/quarantine` | `.hap` (`aarch64-unknown-linux-ohos`) |
