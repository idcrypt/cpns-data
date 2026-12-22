# Data CPNS 2026 untuk tab Journal.IDCrypt

Folder ini berisi data ringkas formasi CPNS 2026 (event Seleksi CASN Nasional 2026) yang dipakai oleh tab **CPNS 2026** di blog Journal.IDCrypt.

| File | Isi |
|---|---|
| `formasi.json` | Data ringkas 28.683 formasi (4,9 MB, 0,5 MB setelah gzip), termasuk blok `saingan` |
| `pelamar.json` | Angka pelamar & submit per instansi dari infografis BKN (21 Des 2026 08.00 WIB) yang digabung ke `formasi.json` |
| `update_formasi.py` | Skrip pengambil data dari API BKN lalu membuat ulang `formasi.json` |
| `build_compact.py` | Versi lama (membaca spf_raw.json) |

## Cara memasang data (sekali saja)

Tab CPNS membaca data dari CDN jsDelivr:

```
https://cdn.jsdelivr.net/gh/idcrypt/cpns-data@main/formasi.json
```

Langkahnya:

1. Buat repo publik baru di GitHub bernama **cpns-data** (akun/organisasi `idcrypt`).
2. Unggah `formasi.json` ke repo itu (branch `main`).
3. Selesai. Tab di blog langsung membaca URL di atas.

Alternatif tanpa jsDelivr: pakai URL raw GitHub
`https://raw.githubusercontent.com/idcrypt/cpns-data/main/formasi.json`, lalu ganti `CPNS_DATA_URL` di theme.

## Pembaruan data berkala

Jalankan `python update_formasi.py` lalu commit/unggah `formasi.json` yang baru.
Kalau mau otomatis, tambahkan workflow GitHub Actions `.github/workflows/update.yml`:

```yaml
name: Update formasi CPNS
on:
  schedule:
    - cron: '17 22 * * *'   # 05:17 WIB setiap hari
  workflow_dispatch:
permissions:
  contents: write
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: python update_formasi.py
      - run: |
          git config user.name "github-actions"
          git config user.email "actions@github.com"
          git add formasi.json
          git diff --cached --quiet || git commit -m "Update formasi CPNS"
          git push
```

Jangkar jsDelivr menyimpan cache beberapa hari. Kalau data belum berubah setelah unggah, panggil:
`https://purge.jsdelivr.net/gh/idcrypt/cpns-data@main/formasi.json`.

## Sumber data

API rekrutmen BKN: `https://api-rekrutmen.bkn.go.id/portal/api` (event, lalu spf/{event_id}).
Data pelamar per instansi tidak tersedia di API; angkanya berasal dari rilis/infografis resmi BKN (belum dimasukkan).
Snapshot terakhir tercantum di `meta.snapshot` pada JSON.

## Data saingan

`pelamar.json` berisi pelamar dan submit per instansi. Untuk memperbarui:
salin angka dari infografis BKN ke `pelamar.json`, lalu jalankan `python update_formasi.py`;
blok `saingan` di `formasi.json` ikut diperbarui. Nama instansi di `pelamar.json`
harus sama persis dengan nama di API (skrip akan berhenti dan menyebut nama yang belum ada).
Rasio pelamar per kursi dihitung otomatis di tab (pelamar instansi dibagi jumlah kursi instansi).
