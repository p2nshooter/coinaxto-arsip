# SERAH-TERIMA 17 Des 2026 — AXTO Coin dan AXTO Wallet

> ⚠ **Repo ini sedang PUBLIK** (berubah 16 Des 2026 ±17.26 UTC; `coinaxto` juga publik sejak ±17.25 UTC). Siapa pun bisa
> membacanya tanpa masuk. Karena itu berkas ini **tidak** memuat alamat wallet, pembagian dana, nama/jalur brankas, nama
> secret, kunci, maupun hash transaksi. Yang boleh: alamat kontrak, status publik, cabang dan PR.
> Berkas lama di repo ini (ditulis saat masih privat) memuat alamat wallet → lihat §3 butir 4.

Pesan pemilik yang melatari berkas ini (dicatat juga di `PERINTAH-16DES-2026.md` §15):

> (pesan 85) „Klo ini dah selesai, catat dulu apa yg blm di kerjakan secara detail dan di branch apa, sy mau pindah prompt nya,
> ini dah kebanyakan, simpan dulu arsip atau foto2/file2 yg di butuhkan“
>
> (pesan 86) „Lanjiut“

Urusan axto.io (museum NFT, situs cabang, kasir) ada di arsip privat `axto-arsip` (`docs-axto/SERAH-TERIMA-17DES-2026.md`);
situs lain di `arsip-umum`. axto.io dan AXTO Coin adalah bisnis terpisah.

## 0. Untuk AI berikutnya — mulai dari sini

1. Baca `CLAUDE.md` repo `coinaxto` (pembagian repo: transaksi di `coinaxto`, situs bisnis di `axtodev`, berkas penting di
   arsip ini), lalu `PERINTAH-16DES-2026.md` (perintah pemilik apa adanya, §1–§15), lalu berkas ini.
2. Perintah baru pemilik soal koin dicatat **kata demi kata** di `PERINTAH-16DES-2026.md` (bagian berikutnya: §16) sebelum dikerjakan.
3. Laporan ke pemilik dalam bahasa Indonesia yang santun, menyapa „Anda“; satu pertanyaan di akhir.
4. Selama repo ini publik: jangan menulis apa pun yang sensitif ke sini.

## 1. Keadaan live (diperiksa 17 Des ±04.20 UTC)

| Hal | Keadaan |
|---|---|
| Token AXTO (Base) | kontrak `0xa9c94851F7eF17217326287DC7827966e4d14d55`, 18 desimal |
| Kolam Uniswap v3 AXTO/USDC 1 % | `0x287091682AB00C0bD59099Fb1f1f2EfD8132eD99` |
| AXTO Wallet | **1.1.0 live** — https://unduh.axto.dev/axto-wallet.apk (versionCode 10100, 853.574 bita). SHA-256 APK `6bead859d54cc883d554408bc56fa6601d7eeb1c18ba9c4f0db35aac928b3696`; diperiksa `apksigner`: tanda tangan v2 + v3, sertifikat `CN=AXTO Wallet, O=AXTO Coin, C=ID`, SHA-256 `8F:C5:1C:98:D3:65:0F:AC:34:C7:59:37:D9:45:0E:5E:C2:92:C3:4C:C1:6A:28:1D:21:ED:C5:D7:68:31:18:2A` (sama dengan 1.0.0, jadi pembaruan diterima Android). `https://unduh.axto.dev/versi.json` menunjuk 1.1.0 |
| Katalog Pasar | https://unduh.axto.dev/katalog.json — 200, `access-control-allow-origin` untuk aplikasi benar. Isi jujur: 10 situs cabang (nfts, 1th–9th `.my.id`), semuanya `buka: false`, Pasar dan koleksi kosong karena belum ada situs cabang yang live |
| axto.dev/wallet | live (axtodev #39): tombol unduh, versi/SHA/sidik jari dibaca dari `versi.json`, tombol „Tambahkan AXTO ke dompet“ |

Isi wallet 1.1.0 (coinaxto PR #16): pemeriksa pembaruan (tiap 6 jam; banner + lembar „Perbarui“), katalog situs cabang
(simpan sementara 1 jam, cadangan bawaan), Jelajah dengan Pasar NFT acak per situs, tab NFT yang memindai log rantai dan
memeriksa kepemilikan (Multicall3), gambar hanya dari `unduh.axto.dev`.

**Pengguna 1.0.0 harus memperbarui sekali secara manual** dari axto.dev/wallet; mulai 1.1.0 aplikasi memberi tahu sendiri bila
ada versi baru.

## 2. Peta cabang dan PR

| Repo | Cabang utama | Cabang kerja `claude/kitab-hadits-ipfs-nspdjz` | PR terbuka | Catatan |
|---|---|---|---|---|
| `coinaxto` | `ccr-9ef9a045-gmv4m2` (ujung `22c8304` = PR #16) | sama dengan cabang utama (sudah diset ulang) | tidak ada | PR #13 (voucher dihentikan), #14 (token baru + kolam), #15 (wallet 1.0.0), #16 (wallet 1.1.0) sudah digabung. Cabang `claude/audit-repo-pending-tasks-em7a63` isinya sudah masuk lewat squash merge |
| `axtodev` | `main` | sama dengan `main` | tidak ada | #39 (halaman /wallet) digabung 17 Des. Cabang lama `claude/expand-articles` (13 Agu, tanpa PR) adalah percobaan situs artikel lama sebelum axto.dev menjadi situs koin — tidak untuk digabung. Cabang lama lain isinya sudah masuk lewat squash merge |
| `coinaxto-arsip` | `claude/kitab-hadits-ipfs-nspdjz` | — | — | arsip ini |

## 3. Sisa pekerjaan koin (urut)

1. **#95 — jawaban „Treasury dan Liquidity kosong“** (pesan 82): sudah dijawab di laporan sesi 17 Des: tampak kosong karena
   token AXTO baru harus diimpor manual di MetaMask (jaringan Base, alamat kontrak token di atas); logo belum muncul di dompet
   lain karena AXTO belum ada di daftar token publik; AXTO Wallet selalu menampilkan logo. Sisa (tindakan pemilik): mengajukan
   AXTO ke daftar token publik (mis. CoinGecko, daftar token dompet). Periksa dulu syarat dan biaya setiap jalur — aturan tetap:
   hanya yang gratis.
2. **#86 — axto.dev sebagai situs utama koin** (repo `axtodev`, publik): data dinamis dari rantai (harga kolam, suplai, kolam),
   portal admin dengan 2FA, logo transparan untuk DEX. Sudah: halaman `/wallet`. Tanpa kunci dan tanpa rincian transaksi di
   repo itu.
3. **#92 — pembayaran NFT situs cabang dengan AXTO** (aturan `PERINTAH-16DES-2026.md` §5) + kontrak lazy mint situs cabang
   (arsip axto butir 13.8), lalu **AXTO Wallet 1.2.0 „Beli dengan AXTO“**: alur beli di dalam wallet, NFT langsung tampil dari
   tanda terima transaksi (`tambahDariTanda` di `koin-axto/wallet/src/nft.js` sudah siap dan teruji). Syarat: situs cabang live
   (zona `.my.id` dipindah pemilik ke akun Cloudflare axto — pemblokir no. 1 di arsip axto) dan uji kontrak lulus. Gas: izin
   pemilik pesan 79.
4. **#91 — data penting koin** (pesan 77: „Karena skrg semuanya terbuka, jgn lupa pindahkan semua ke database yg ga mampu dan
   sangat sulit bisa di ketahui hacker“): berkas lama di repo ini memuat alamat wallet (±26 alamat bukan kontrak di
   `ATURAN-SEMENTARA.md`, `AXTO_COIN_ADDRESS_16DES.txt`, `KOIN-AXTO.md`, `PERINTAH-16DES-2026.md`, `TOKENOMIKA-AXTO.md`); tidak ada
   kunci privat atau frasa pemulihan. Usul: (a) pemilik mengembalikan `coinaxto-arsip` (dan `coinaxto`) ke **privat** —
   satu-satunya cara menyembunyikan riwayat git; (b) sesudah itu, bila pemilik mau, salinan terenkripsi di R2 privat akun axto.
   Menghapus dari berkas saja tidak menghapus dari riwayat.
5. **Isi Pasar NFT** begitu situs cabang live: ubah `koin-axto/wallet/katalog/katalog.json` di `coinaxto` (skema 1: situs
   `buka: true`, butir Pasar menaut ke situsnya sendiri, gambar ≤ 300 KB di `katalog/gambar/`, koleksi harus kontrak yang ada di
   rantai — diperiksa `scripts/periksa-katalog.mjs --periksa-rantai`) → PR → gabung → `koin-katalog.yml` menerbitkan. Tidak perlu
   rilis APK.
6. **Rilis wallet berikutnya**: naikkan `version` di `koin-axto/wallet/package.json` (versionCode dihitung otomatis) → PR (CI
   `koin-wallet.yml`: uji + bangun APK) → gabung → APK + `versi.json` terbit dan wallet lama menawarkan pembaruan. **Sertifikat
   penanda tangan tidak boleh berubah selamanya**; skrip terbit berhenti (tidak membuat kunci baru) bila kunci tidak bisa dibuka.
   Jaringan lain menyusul bertahap (pesan 82).

## 4. Pemeriksaan wallet 1.1.0 (sesi ini)

`npm test` 26/26 · pemeriksa katalog (dengan cek rantai) lulus · bangun `www/` lulus · shellcheck dan actionlint bersih ·
uji Playwright (Pixel 7, katalog dan versi tiruan): 10 ubin Pasar, gambar rusak tersingkir, banner/lembar pembaruan tampil, tanpa
galat konsol selain 404 yang disengaja · pindai kebocoran seluruh diff PR: hanya alamat kontrak publik dan alamat uji · CI PR
hijau (`apk`, `katalog`) · run terbit sesudah gabung hijau · periksa live: SHA APK, sertifikat, versionCode, CORS katalog.

## 5. Yang sengaja tidak disimpan

Tangkapan layar uji wallet (memuat frasa pemulihan dan alamat wallet uji — tidak boleh di repo publik; bisa dibuat ulang dari
kode), keystore uji, hasil bangun dan cache. Rancangan wallet pemilik dan logo asli sudah ada di `wallet-axto/` dan `logo-asli/`.
