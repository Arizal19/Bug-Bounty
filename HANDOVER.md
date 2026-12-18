# HANDOVER — Bug-Bounty

> Serah terima konteks untuk chat/sesi baru. Tempel isi file ini (atau arahkan Claude ke repo ini) lalu tulis: "Lanjutkan dari konteks ini."
> Dibuat: 2026-12-19 · Pemilik: Arizal Efwan (independent security researcher, defensif + ofensif)

## Apa ini
Repo **Recon deep + Attack Pattern** — kumpulan skill & tooling bug bounty / offensive / OSINT / Web3 yang portabel ("bounty-pack"), siap dipasang di host/instance lain. Identitas & kredensial pribadi SUDAH di-scrub (diganti placeholder `RESEARCHER_NAME` / `RESEARCHER_EMAIL` / `GITHUB_USER` / `BC_ALIAS`); `.scrubbed` mencatat 29 file ter-scrub.

**Visibility: PUBLIC.** Jangan commit `.env`, kunci, hasil scan, atau PoC berisi target nyata (sudah dicegah `.gitignore`: `.env*`, `*.key/*.pem/*.p12`, `output/`, `results/`, `*.pcap/*.log/*.zip`).

## Struktur
```
bounty-pack/
├── skills/   ~136 skill: security/ (117), tob/ (28 Trail-of-Bits), hunt-*/ (checklist per vuln-class), attack-flows, audit-*, exploit-*, web2/web3, osint, report
├── data/     wordlists, poc-techniques, poc-plans, bug-bounty/reference  (folder sangat besar — ~173k file)
├── INSTALL.md   cara pasang di host baru
└── TOOLING.md   install tools per fase 0A–0F
```
- `MANIFEST.json` — daftar lengkap skill yang disalin + tanggal generate.
- Repo besar (±177k file); clone penuh lambat. Untuk kerja ringan pakai `--depth 1` dan hindari menyentuh `bounty-pack/data/`.

## Cara pakai (ringkas, dari TOOLING.md)
- Fase 0A intake scope → skill `bb-methodology`, `bb-audit-launcher`, `recon-scope-triage`; baca policy PDF via `pymupdf`.
- Fase 0B recon → subfinder, httpx, katana, gau, assetfinder, anew, dnsx (go install).
- Fase 0C scan/fuzz (13 tool WAJIB) → nuclei (+templates), ffuf, dalfox, arjun, jsluice, qsreplace, page-fetch, sqlmap.
- Prasyarat: Go ≥ 1.21, python3/pip, jq.

## Preferensi laporan (penting untuk output)
Laporan bug bounty/security dibuat **PDF profesional**: tipografi rapi, severity chips, bagian **Finding + Reproduce lengkap**, TANPA bagian summary. Severity dinilai **setinggi yang masih bisa dipertahankan**. Judul & nama file diberi tag severity. **Token/payload ditulis penuh** (bukan diredaksi) demi reproduksi lengkap.

## Terkait (di luar repo ini)
Repo ini adalah bagian "toolkit" dari proyek besar **bug bounty automation pipeline**: recon → triage/exploitation → validation gate, dengan beberapa workflow pribadi diintegrasikan. Model AI yang dipakai di pipeline (Des 2026): DeepSeek V4 Pro & GLM-5.4 (reseller surplusintelligence.ai), DeepSeek "uncensored" & GLM-5.3 (self-host), DeepSeek Flash 1M, Claude Opus 5.5, Gemini Hydrogen. Burp Suite dipakai untuk tes manual, bukan bagian otomatisasi.

## Langkah berikutnya / terbuka
- Menyatukan workflow pribadi ke dalam pipeline recon → triage → validation gate.
- Jaga agar tidak ada identitas/kredensial bocor saat menambah skill baru ke repo publik ini.
