# petualang-ops-rimba — pusat kendali jarak jauh game "Petualang Hewan"

Repo ini **sengaja kecil**. Yang hidup di sini hanya satu berkas kendali: **`config.json`**.
Game membaca berkas ini **setiap kali dibuka**, jadi perubahan di sini langsung berlaku tanpa memasang app baru.

## Cara mengubah dari HP (tanpa PC)
1. Buka `github.com/AWPdeveloper/petualang-ops-rimba/blob/main/config.json`
2. Ketuk **pensil** (Edit this file)
3. Ubah isinya, gulir ke bawah, ketuk **Commit changes**
4. Tutup game lalu buka lagi — nilai baru terbaca (±1 menit propagasi)

## Kunci yang boleh diubah
| Kunci | Arti | Nilai sekarang |
|---|---|---|
| `ads.native_off` | `true` = matikan iklan AdMob layar penuh, pakai iklan rumah; `false` = hidupkan AdMob | `true` (pagar layar beku) |
| `ads.interstitial_unit`, `ads.rewarded_unit`, `ads.banner_unit` | ID unit iklan AdMob produksi | 3 ID live |
| `ads.interstitial_every_rounds` | iklan sela tiap berapa ronde | 6 |
| `ads.interstitial_max_per_day` | batas iklan sela per hari | 4 |
| `ads.rewarded_optional_every_rounds` | tawaran iklan hadiah tiap berapa ronde | 3 |
| `energy.regen_minutes` | menit untuk isi ulang 1 energi | 5 |
| `energy.cap`, `energy.cost_per_round`, `energy.ad_valve_max_per_day` | energi maksimal, biaya per ronde, katup iklan per hari | 5, 1, 3 |
| `rate_url` | link yang dibuka tombol biru "Beri Bintang & Komentar" pada iklan rumah | halaman rating Play Store |
| `maintenance.active`, `maintenance.message` | tutup app sementara dengan pesan | mati |
| `force_update.active`, `min_version`, `url` | paksa pemain memperbarui app | mati |
| `announcement.active`, `text`, `btn_label`, `url` | pengumuman di dalam app | mati |
| `notify.*` | notifikasi (energi penuh, misi, streak, izin orang tua) | semua mati |
| `unlock_codes`, `admin_codes` | kode buka hadiah, kode admin | `gift-awp`, `awp-admin` |

Semua nilai **divalidasi di dalam app**: alamat yang bukan `http/https` ditolak, angka di luar batas
dikunci ke batas, dan bila repo tak bisa dibaca app memakai nilai bawaan — game tetap jalan.

## Yang TIDAK ada di repo ini (dan memang jangan)
- **Sumber game & proyek Android** — ada di cadangan pribadi (arsip `petualang-hewan-sumber-*.tar.gz`).
- **`release.keystore`** (kunci penandatanganan APK/AAB) — **jangan pernah** diunggah ke repo publik.
  Tanpa kunci itu Play Store menolak pembaruan app. Simpan di repo **privat** atau drive pribadi.
- **APK/AAB hasil bangun** — besar dan tak perlu di sini.

Repo ini publik karena app harus mengambil `config.json` tanpa kunci. Jangan taruh rahasia apa pun di sini.
