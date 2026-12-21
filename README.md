# animated-octo-umbrella — render Asal Rakit

Repo publik ini **hanya** berisi workflow render GitHub Actions untuk channel Asal Rakit. Kode, aset, naskah, dan audio ada di repo utama (privat) dan diambil saat run lewat secret `ASAL_RAKIT_READ_TOKEN` (token fine-grained, Contents: Read-only, hanya repo utama). Tidak ada yang disalin ke sini.

## Cara kerja (`.github/workflows/render.yml`)
1. **siapkan** — checkout `render/` episode di `ref`, baca `render.json` + `shards.json`, buat matrix.
2. **render** — 20 job paralel (`fail-fast: false`), tiap job `npm ci`, render rentang framenya dengan Remotion (`--gl=swangle`), cek jumlah frame, unggah `frames-NN` (3 hari).
3. **gabung** — unduh semua frame, R8/R2/R4, gabung frame + audio final jadi MP4 (H.264 + AAC 48 kHz), cek video, unggah `epNN-final` (MP4, 30 hari) dan `epNN-qc` (laporan, 30 hari).

## Memicu (Actions → render → Run workflow)
- `episode`: folder episode, mis. `04-mesin-tetas-telur`
- `ref`: tag/commit repo utama, mis. `ep04-siap-render`
- `shards`: kosong = semua; untuk mengulang job gagal mis. `3,7` dan isi `frames_run` dengan ID run sebelumnya
- `uji`: uji runner saja, mis. `0-9,1880-1889` (tanpa MP4)

Keamanan: hanya `workflow_dispatch`, `permissions` minimal, action dikunci ke commit, token tidak dicetak, artifact hanya frame/MP4/laporan QC. Riwayat run di `RENDERS.md`.
