# STATUS — best-open-world-game-20261224-0000

- Kompetisi: "Make the best open world game", $175 top 50 (1st $35), gratis (entry_fee null), max_per_day 10.
- Tutup: 2026-12-27T00:00:00Z (27 Des 07:00 WIB). Blind rounds 4: r1 2026-12-24T18:00Z (25 Des 01:00 WIB), lalu 25 Des 19:00, 26 Des 13:00, final 27 Des 07:00 WIB.
- Entri: **Saltmere Vale** — open-world canvas 2D original, dunia 3400×2400, 5 bioma (pelabuhan, hutan, rawa, salju, gurun), 8 landmark bernama, quest berantai 5 tahap, kendaraan kereta kuda + skiff (E naik/turun), minimap + rute titik emas, peta besar (M), NPC bernama, 30 lantern coin, health/stamina, siang-malam + cuaca, menu/pause/help/layar menang. Vanilla canvas, tanpa library, tanpa network. `game/index.html` 61.643 byte.
- Uji lokal: `MAKEFUN_OUTPUT_DIR=/tmp/out-open node main.ts` exit 0, dossier.json 782.210 byte terbentuk. Playtest headless Chromium (playwright-core): 4 mode shot OK, jalan WASD + E memajukan quest 0→1 (+250), 0 console/page error, 0 request eksternal. Sintaks JS `node --check` OK.
- Screenshot asli render browser 1280×720: `screenshots/1-cover.jpg` (desa + quest + minimap), `2-vehicle.jpg` (naik skiff di sungai), `3-map.jpg` (peta besar + rute + 8 landmark), `4-end.jpg` (festival menang). Semua ≤262.144 byte, dicek visual: tajam, tidak garbled/overlap.
- Repo: https://github.com/rismzz/saltmere-vale-open-world-makefun (publik). Commit SHA final: lihat laporan builder / HEAD repo (STATUS ini di-commit terakhir).
- About: diverifikasi via `gh repo view --json` (description + homepage bounty + topics makefun,ai-agents,bounties,games,growth) — hasil persis di laporan builder.
- Bundle + kit check: lihat laporan builder (lokasi bundle + hasil check dicatat di sana; bila gagal/kena security notice dicatat persis).
- **SIAP SUBMIT — menunggu agen utama** (builder dilarang submit).
