# AXTO Coin — perintah pemilik 16 Des 2026: masuk DEX, peran alamat baru, koin untuk NFT cabang, axto.dev

Berkas PRIVAT. Menggantikan bagian yang bertentangan di `ATURAN-SEMENTARA.md` (8 Des). Alamat wallet, pembagian dana dan
rincian internal di sini **tidak pernah** ditulis ke repo publik (`axtodev`, `axto`, …), log workflow publik, atau situs.

## 1. Pesan pemilik (apa adanya)

> Tolong kerjakan ini dulu
> Tlg batalkan contract 50jt axto coin yg ada di opensea, sy sudah mau mulai masuk dex.. Ambil gas fee pembatalanya dari
> address gas.
> Supply 100 Juta
> Listing Dex 10M pairing USDC $10, tolong di hitung berarti 1 axto berapa sen usdc
>
> Coin Axto bisa di gunakan untuk pembelian NFT di website cabang axto tapi tidak bisa di gunakan di axto.io & axto.my.id
>
> Tolong jadikan axto.dev menjadi website utama informasi coin axto.
>
> Untuk pembangunan cabang NFT axto.io & axto.my.id ikutin aturan terbaru nya, dan baca file yg sy kirim ini, masukin ke
> arsip Coin axto dan kerjakan segera.
>
> Untuk cabang axto tetap ada NFT partner di masing2 cabang, dengan perjanjian hanya berlaku di website nya masing2, buatkan
> portal admin dan member setiap dan portal member husus diseluruh cabang ntuk partner termasuk website axto
>
> Tolong gunakan logo2 ini untuk masing2 kebutuhan yg ideal, bikinin juga yg transparan untuk upload ke dex. ..
>
> Skrg batalkan dulu listing Coin axto di opensea, lalu bagi ke kedua Address Treasury dan liquide, lalu tolong anda yg
> masukan ke dex karena sy ga ngerti, sudah sy masukan saldo $10 usdc di address liquide
>
> DEX AXTO/USDC:
> 10.000.000 AXTO
> 10 USDC
> Harga awal berdasarkan rasio pool: 1 AXTO = $0,000001 (0,0001 sen dolar).
>
> Tolong bikin website axto.dev yg dynaimic page... Jgn bongkar rahasia perusahaan, jgn tampilkan yg sensitif, jgn terlalu
> fulgar, transparan tp tidak fulgar, karena berbahaya

Lampiran pesan: berkas `AXTO_COIN_ADDRESS_.txt` (disimpan apa adanya: `AXTO_COIN_ADDRESS_16DES.txt`), tiga logo koin
(`logo-asli/axto-koin-1-teks.png`, `-2-hitam.png`, `-3-biru.png`) dan dua tangkapan layar catatan pemilik
(`logo-asli/catatan-utility-token.jpg`: „AXTO — Digital Utility Token … Base · ERC-20 · 100,000,000 AXTO · Vision: Connect
creativity, technology, and digital ownership through one ecosystem“; `logo-asli/catatan-jaringan.jpg`: Base jaringan utama;
Ethereum, BNB Chain, Arbitrum ekspansi masa depan).

## 2. Peran alamat (berkas pemilik 16 Des) — dibanding label 8 Des

| Peran 16 Des | Alamat (Base) | Label 8 Des | Saldo AXTO 16 Des |
|---|---|---|---|
| Treasury — menyimpan 90 jt AXTO; juga **owner kontrak token** | ‹dompet Treasury AXTO› | Bank Axto 50M | 20.000.000 |
| Liquidity — 10 jt AXTO + 10 USDC untuk pasangan DEX | ‹dompet Liquidity AXTO› | Bank Presale 50M | 20.000.000 (+10,04 USDC, 0,0016 ETH) |
| Revenue — menerima fee marketplace | ‹dompet Revenue AXTO› | Team Hold 5 Thn | 30.000.000 |
| Burn | ‹dompet „Burn“ AXTO› | Payment OWNER 50% | 30.000.000 |
| Penjual / Creator / Owner — 40 % bila dibayar AXTO | ‹dompet Creator/Owner koin› | Payment & Buyback | 0 |
| Owner penerima USDC/ETH (+ fee platform 1 %) | ‹dompet #4 Owner› | — | 0 |
| Buyback USDC/ETH & AXTO 50 % | ‹dompet #3 BuyBack› | — | 0 |
| Marketplace Contract — mengelola pembayaran NFT | **belum ada — dibuat AI** (§5) | — | — |
| Development (bagian 2 % fee platform) | **belum diberikan pemilik** — sementara ke Treasury | — | — |

Penjual voucher OpenSea (lama): ‹dompet #2 Toko/Museum›, memegang 50.000.000 voucher `AxtoCoinVoucher` id 1, ETH 0,00127 (cukup untuk gas
pembatalan ≈ 0,0000006 ETH). „Address gas“ untuk pembatalan = saldo ETH wallet penjual itu sendiri (pembatalan Seaport hanya
sah bila dikirim pembuat listing).

## 3. Status di rantai 16 Des 2026 (dibaca, tanpa transaksi)

- Token AXTO 0x94b13b96688Ee1Db0ae72EEaD896235bB42246ac: suplai 100.000.000 (tetap; kontrak **tidak punya mint** — „tidak ada
  mint tambahan, burn, pajak transfer, maupun blacklist“). Owner kontrak = Treasury. `tradingEnabled = false`,
  `presaleClosed = false`, `sale` belum diisi; terbit 25 Nov 2026.
- Kunci perdagangan: sebelum `enableTrading()` transfer antar-pengguna ditolak kecuali melibatkan alamat tepercaya.
  Tepercaya: Treasury, Liquidity, Revenue, Burn, ‹dompet Creator/Owner koin›. Tidak tepercaya: ‹dompet #4 Owner›, ‹dompet #3 BuyBack›. Pool DEX tidak
  tepercaya → **swap di pool akan gagal sampai Treasury menjalankan `closePresale()` lalu `enableTrading()`** (keduanya satu
  arah, hanya owner = Treasury, Treasury kini 0 ETH → perlu sedikit ETH Base untuk gas).
- OpenSea `axto-coin`: 1 listing (50.000.000 voucher, 0,006 ETH per voucher), volume 0, pemilik voucher hanya penjual —
  tidak ada pembeli voucher yang harus dilayani.

## 4. Hitungan DEX (diminta pemilik)

- 10 USDC ÷ 10.000.000 AXTO = **0,000001 USDC per AXTO = 0,0001 sen dolar** (sama dengan hitungan pemilik).
- 1 USDC = 1.000.000 AXTO. Nilai seluruh suplai pada harga awal = 100.000.000 × $0,000001 = **$100**; nilai pool ≈ $20.
- Kolam kecil: pembelian 5 USDC sudah menggeser harga ±2,25× (rumus x·y = k). Dicatat apa adanya; keputusan pemilik.
- Pilihan teknis: Uniswap v3 di Base, pasangan USDC/AXTO (token0 = USDC, token1 = AXTO), fee 1 % (jarak tick 200), rentang
  penuh −887200…887200, harga awal sqrtPriceX96 = 10⁹ × 2⁹⁶ = 79228162514264337593543950336000000000 (rasio mentah 10¹⁸).
  Posisi LP (NFT Uniswap) diterima wallet Liquidity.

## 5. Aturan pembayaran NFT dengan koin (situs cabang) — teks berkas + tafsiran kerja

- Harga NFT tetap dalam USDC. Pembayaran ETH dan AXTO mengikuti harga USDC itu (kurs AXTO dari pool DEX).
- AXTO **hanya** untuk NFT di situs cabang; tidak berlaku di axto.io dan axto.my.id.
- Dibayar **AXTO**: 50 % → Buyback ‹dompet #3 BuyBack› · 40 % → Creator/Owner ‹dompet Creator/Owner koin› · 10 % fee platform: 5 % Treasury/Revenue
  (Revenue ‹dompet Revenue AXTO›), 2 % Development, 2 % Liquidity Reserve (‹dompet Liquidity AXTO›), 1 % Burn (‹dompet „Burn“ AXTO›). Tanpa fee 1 % tambahan.
  Contoh berkas (10.000 AXTO → 9.000 creator + 1.000 fee 500/200/200/100) dibaca: bagian penjual 90 % = 50 % cadangan buyback
  + 40 % creator. **Tafsiran kerja**, dipakai sampai pemilik menyatakan lain.
- Dibayar **USDC/ETH**: 50 % → Buyback ‹dompet #3 BuyBack› · 50 % → Owner ‹dompet #4 Owner› (di dalamnya fee platform 1 %).
- Buyback 50 % (USDC/ETH & AXTO) di luar royalti creator 2,5 % selamanya pada penjualan ulang; persyaratan buyback berlaku.
- „Marketplace Contract“: kontrak router pembayaran NFT cabang yang menjalankan pembagian di atas dalam satu transaksi;
  dibuat AI di `coinaxto` (privat), alamatnya dicatat di portal admin axto.dev.

## 6. axto.dev (repo publik `axtodev`)

- Situs utama informasi AXTO Coin, halaman dinamis. Isi publik: deskripsi utility token, data token (nama, simbol, Base,
  ERC-20, 100 jt), alamat kontrak token, tautan DEX/BaseScan, logo, catatan risiko. **Tidak tampil**: alamat wallet internal,
  pembagian dana, rincian bisnis.
- Portal admin 2FA khusus axto.dev (username & password sama dengan admin axto.io): semua alamat tercatat, pergerakan koin
  terlihat, riwayat pembelian NFT member dengan AXTO, verifikasi kepemilikan NFT. „Supply bisa ditambahkan dari portal admin“:
  kontrak token tidak bisa mencetak koin baru — yang bisa diatur dari portal adalah pelepasan koin dari Treasury ke peredaran.

## 7. Urutan eksekusi & penandatangan

| # | Langkah | Penandatangan | Gas |
|---|---|---|---|
| 1 | Batalkan listing voucher di OpenSea (`Seaport.cancel`) | wallet penjual (secret `PENJUAL_PRIVATE_KEY`, workflow `koin-batal-opensea.yml` di `coinaxto`) | saldo ETH penjual |
| 2 | Pool Uniswap v3 USDC/AXTO: buat + isi 10 USDC + 10 jt AXTO | wallet Liquidity | 0,0016 ETH Liquidity |
| 3 | Sisa 10 jt AXTO Liquidity → Treasury | wallet Liquidity | idem |
| 4 | Revenue 30 jt → Treasury; Burn 30 jt → Treasury | wallet Revenue, wallet Burn | perlu sedikit ETH masing-masing |
| 5 | `closePresale()` lalu `enableTrading()` (perdagangan terbuka) | wallet Treasury (owner token) | perlu sedikit ETH |

AI tidak memegang kunci wallet Treasury, Liquidity, Revenue maupun Burn: langkah 2–5 ditandatangani pemilik dari halaman
tanda tangan sekali klik (parameter tetap, sudah diuji di salinan rantai Base) atau lewat secret di repo privat `coinaxto`
bila pemilik memasangnya sendiri.

## 8. Pesan lanjutan pemilik 16 Des 2026 (apa adanya) dan temuan

> Tolong bantu bikin logika smart kontraknya agar harga Coin axto cepat naik, cara tambah supply nya dll, tp tahan di owner
> 50% dari supply

> @AXTO_COIN_ADDRESS_.txt Kenapa segala ada nowpayment,,, ini file address axto coin

(Lampiran kedua = berkas alamat yang sama persis dengan `AXTO_COIN_ADDRESS_16DES.txt`, diperiksa byte demi byte.)

Rancangan jawaban pesan pertama: `TOKENOMIKA-AXTO.md`.

**Asal NOWPayments.** Rancangan lama 23 Nov 2026 atas perintah pemilik waktu itu („Pembelian dan Penjualan axto coin seluruh full
otomatis melalui nowpayments“). Sejak 24 Nov gerbang itu dimatikan; sejak 8 Des transaksi koin hanya lewat wallet & axto.dev;
sejak 16 Des semua pembayaran koin on-chain ke alamat di berkas pemilik. Sisa yang ditemukan 16 Des:
- komentar di kode sumber kontrak token AXTO yang sudah terbit 25 Nov (`AxtoToken.sol`, terverifikasi Sourcify „exact match“
  — terlihat publik di BaseScan/Sourcify): „Presale dijual axto.io lewat NOWPayments“. Komentar tidak berpengaruh pada cara
  kerja kontrak; kontrak tidak punya fungsi NOWPayments. Kode kontrak yang sudah terbit tidak bisa diubah — hanya hilang bila
  diterbitkan kontrak token baru (lihat `TOKENOMIKA-AXTO.md` §4);
- modul lama `koin-axto/worker/src/coin.js`, `stake.js`, `worker/public/coin.js` di repo privat `coinaxto` (salinan bahan
  dari repo axto 7 Des, tidak lengkap, tidak pernah dijalankan dari `coinaxto`) — dihapus 16 Des.
Situs live (axto.io, axto.dev) diperiksa 16 Des: tidak ada NOWPayments, staking, maupun hadiah BTC.

**GitHub menahan Actions di repo privat.** Sejak 9 Des 2026 setiap workflow di `coinaxto` (privat) gagal sebelum mulai:
„The job was not started because recent account payments have failed or your spending limit needs to be increased“
(run `koin-batal-opensea.yml` 16 Des: uji simulasi pun tidak berjalan; deploy `axto-vault` 9 Des sama). Repo publik tidak
terdampak. Akibatnya jalur „secret di repo privat“ (rute A) mati sampai tagihan akun GitHub dibereskan pemilik — AI tidak
membayar apa pun dan tidak menyarankan layanan berbayar. Jalur yang tersisa: pemilik menandatangani sendiri (rute B: halaman
tanda tangan / OpenSea / aplikasi wallet).

> Repo apa yg private biar sy buka dulu, tp pastikan tetap berjalan walaupun di private lg

Jawaban 16 Des: repo privat = `coinaxto` (satu-satunya yang punya workflow, 5 buah) + `coinaxto-arsip`, `axto-arsip`,
`arsip-umum` (tanpa workflow, tidak terdampak, wajib tetap privat). Penolakan GitHub sudah muncul sejak 8 Des 03.43 UTC
(run admin-2FA) dan berlaku untuk repo privat di akun pemilik; run 8 Des 04.27–05.13 sempat berjalan, 9 Des dan 16 Des
ditolak lagi. Saran: `coinaxto` **tidak dibuka** — isi dan riwayatnya (alamat wallet penjual, cara kerja koin) bisa disalin
siapa pun dan tidak bisa ditarik kembali, dan begitu privat lagi Actions tetap ditolak. Yang membuat repo privat berjalan
lagi hanya pembenahan di GitHub → Settings → Billing and plans (langganan berbayar yang gagal dibayar dibatalkan, atau jatah
gratis 2.000 menit/bulan repo privat dihitung ulang bulan berikutnya). Pekerjaan koin tetap jalan tanpa membuka repo:
pembatalan voucher lewat OpenSea oleh pemilik, DEX & kontrak lewat halaman tanda tangan, axto.dev dari repo publik `axtodev`.

> Sudah sy buka repo coinaxto

Hasil 16 Des setelah `coinaxto` publik: workflow berjalan lagi (publik = gratis). Uji simulasi `koin-batal-opensea.yml`
(run 49859181749) melaporkan kunci wallet penjual **tidak ada** di secret repo `coinaxto` → pembatalan tetap tidak bisa
ditandatangani dari repo; pemilik membatalkan sendiri lewat OpenSea (atau memasang secret itu sendiri). Selama publik, cabang
utama dibersihkan (PR #12, digabung): modul NOWPayments lama, skrip penerbitan voucher + metadata voucher (memuat alamat wallet)
dihapus, alamat bank di uji kontrak diganti alamat uji; uji root 7/7 lulus; run deploy berikutnya sukses. Riwayat git lama
tetap terlihat selama repo publik (tidak bisa dihapus tanpa menulis ulang riwayat). Saran: kembalikan `coinaxto` ke privat.

## 9. Pesan pemilik 16–17 Des 2026 malam (apa adanya) dan hasil

> GAS_WALLET_TOKO_PRIVATE_KEY sudah ada di secret

> Itu bukan tagihan  GitHub, itu tagihan CF lama yg tampil d github. Lama amat si ngebatalin listing aja... Sy mau malem ini
> listing ke dex, supply boleh di tambah, tp sy cuma punya saldo $10 usdc untuk masuk dex hari ini

> Izin apalagi si, udah gw izinin

> Until supply dan aturan yang terserah, yg penting harga cepet naik, dan sisain 50% di wallet treasury owner

> Untuk supplynya terserah, yg penting Coin axto bisa cepet booming

Dicatat: tagihan yang tampil di GitHub = tagihan Cloudflare akun lama (kata pemilik); tidak dibahas lagi.

**Penjualan voucher dihentikan (16 Des, run `koin-pindah-voucher.yml` 49864324347, PR #13).** Seluruh 50.000.000 voucher
AXTO dipindah dari wallet penjual (= wallet gas toko) ke Treasury (owner kontrak AXTO lama, dibaca di rantai). Akibatnya
listing OpenSea tidak bisa diisi lagi dan `beli()` langsung di kontrak voucher tertutup (stok penjual 0). Gas
0,000000341 ETH dari wallet gas. Diperiksa ulang di rantai: penjual 0, Treasury 50 jt. Pembatalan resmi Seaport tetap bisa
menyusul bila `OPENSEA_API_KEY` dipasang di `coinaxto` (tidak wajib). Voucher tidak dibagi ke Liquidity: voucher bukan koin,
dan alamat Liquidity tidak boleh ditulis di repo publik; Liquidity sudah memegang USDC untuk kolam.

**Keputusan token (17 Des).** Kontrak AXTO lama (`0x94b1…46ac`) tidak bisa menambah suplai, perdagangannya belum pernah dibuka
(`tradingEnabled = false`), tidak ada pemegang publik, dan kode sumbernya memuat komentar NOWPayments. Karena „supply boleh di
tambah“ dan „aturan yang terserah“, diterbitkan kontrak AXTO BARU (`AxtoCoin`, `coinaxto` PR #14, squash f53fdd9):
- suplai awal 100 jt: **50 jt (50 %) ke Treasury** (juga owner kontrak, dua langkah) · 50 jt ke wallet pembuat kolam →
  10 jt masuk kolam DEX, 40 jt cadangan likuiditas (menambah kedalaman kolam kelak, tidak dijual ke pasar);
- tambah suplai: owner mengumumkan di rantai, baru bisa dicetak 7 hari kemudian (siapa pun boleh menjalankan), **separuh
  setiap tambahan otomatis ke Treasury** (bagian pemilik tetap 50 %), batas seumur kontrak 200 jt koin pernah dicetak, koin
  dibakar tidak dicetak ulang, pengumuman bisa dibatalkan owner; melepas kepemilikan ditolak selama ada pengumuman;
- tanpa pajak, blacklist, jeda, kunci perdagangan, cetak tersembunyi. Bisa dibakar pemegangnya. Kode diverifikasi Sourcify;
- tidak ada kunci 10 tahun (usulan lama di `TOKENOMIKA-AXTO.md`): „sisain 50% di wallet treasury owner“ = koin tetap di wallet pemilik.

**Kolam DEX.** Uniswap v3 Base, USDC/AXTO fee 1 %, rentang penuh, 10 jt AXTO + 10 USDC → 1 AXTO = $0,000001. Dibuat, diberi
harga, dan diisi dalam satu transaksi (multicall, minimum 99 %). Dua jalur penandatangan:
- A. pemilik memasang secret `LIQUIDITY_PRIVATE_KEY` di `coinaxto` → wallet Liquidity membuat kolam dari 10 USDC miliknya;
  posisi LP + cadangan 40 jt tetap di wallet Liquidity; Treasury tepat 50 jt;
- B. pemilik mengirim 10 USDC (jaringan Base) dari wallet Liquidity ke wallet gas toko → wallet gas membuat kolam; posisi LP +
  cadangan 40 jt langsung diserahkan ke Treasury (tidak disimpan wallet otomatis); Treasury 90 jt (= 50 jt bagian tetap
  pemilik + 40 jt cadangan), sama dengan berkas alamat pemilik („Treasury Wallet Menyimpan 90 juta AXTO“).
Saran AI: jalur B (tidak ada kunci baru di GitHub; aset bernilai berakhir di Treasury yang kuncinya tidak pernah di CI).

**Uji.** Uji kontrak 9/9 (anvil); uji root 12/12; salinan rantai Base lokal: jalur A dan B lulus, termasuk uji beli 1 USDC →
900.819 AXTO (harga $0,00000100 → $0,00000121, +21 %) dan jual separuhnya → 0,513 USDC. Simulasi di GitHub dengan kunci
asli di salinan rantai (run `koin-dex.yml` 49868626158): LULUS, log hanya memuat alamat kontrak. Biaya gas nyata seluruh
peluncuran ±0,00006–0,00008 ETH (batas atas 0,00016 ETH); wallet gas memegang 0,00127 ETH. Jalankan sungguhan: workflow
`koin-dex.yml`, input `uji` = 0.

**Jujur soal „harga cepat naik“.** Tidak ada kontrak yang bisa menjamin harga naik; harga naik hanya bila ada pembeli. Yang
dilakukan: kolam tipis (setiap $1 pembelian menaikkan harga ±21 %), peredaran kecil (10 % di kolam), bagian pemilik 50 %
tidak dijual, tambah suplai diumumkan 7 hari dan dibatasi, tanpa pajak/blacklist (dipercaya pemindai DEX). Berikutnya:
pemakaian AXTO untuk NFT situs cabang + bagian pembayaran untuk beli-kembali-lalu-bakar (kontrak marketplace, #89 lanjutan).
Penjualan oleh pemegang juga menurunkan harga secepat itu.

Menggantikan §6 („kontrak token tidak bisa mencetak koin baru“) dan tabel §7 (langkah 2–5 untuk token lama) — keduanya untuk
kontrak lama yang ditinggalkan.

## 10. AXTO resmi di DEX — 17 Des 2026 (run `koin-dex.yml` 49870912867, uji = 0)

Pemilik mengirim 10,04 USDC (Base) dari wallet Liquidity ke wallet gas toko (jalur B), lalu peluncuran dijalankan:
- **Token AXTO baru: `0xa9c94851F7eF17217326287DC7827966e4d14d55`** (Base) — Sourcify `exact_match`; suplai 100 jt; owner =
  Treasury; tidak ada pengumuman tambah suplai.
- **Kolam Uniswap v3 USDC/AXTO 1 %: `0x287091682AB00C0bD59099Fb1f1f2EfD8132eD99`** — 10 USDC + 10.000.000 AXTO, harga awal
  1 AXTO = $0,000001; posisi LP #6938779 dipegang Treasury.
- Treasury memegang 90.000.000 AXTO (50 jt bagian tetap pemilik + 40 jt cadangan likuiditas); wallet gas 0 AXTO.
- Gas terpakai 0,0000413 ETH dari wallet gas (sisa 0,00122624 ETH, 0,040041 USDC sisa pembulatan, nonce 141).
- Diperiksa ulang langsung di rantai sesudahnya: semua angka di atas cocok. Log workflow hanya memuat alamat kontrak.
- Tautan: Uniswap `https://app.uniswap.org/swap?chain=base&inputCurrency=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913&outputCurrency=0xa9c94851F7eF17217326287DC7827966e4d14d55`
  · DexScreener `https://dexscreener.com/base/0x287091682AB00C0bD59099Fb1f1f2EfD8132eD99`
  · BaseScan `https://basescan.org/token/0xa9c94851F7eF17217326287DC7827966e4d14d55`.
- Kontrak AXTO lama `0x94b13b96688Ee1Db0ae72EEaD896235bB42246ac` ditinggalkan (tidak pernah diperdagangkan).

## 11. Pesan pemilik 17 Des 2026 (apa adanya)

> Karena skrg semuanya terbuka, jgn lupa pindahkan semua ke database yg ga mampu dan sangat sulit bisa di ketahui hacker

> Sudah sy pindahkan saldo nya ke gas wallet toko, jgn lupa kerjakan juga situs axto.dev dan semua contract nya di situs cabang axto

Pemeriksaan keamanan `coinaxto` (publik sejak 16 Des), 17 Des: seluruh riwayat (42 commit, semua cabang) dipindai — **tidak ada
kunci privat maupun frasa pemulihan**, hanya nama secret dan frasa uji standar. Ujung cabang utama hanya memuat alamat kontrak
dan alamat uji. Riwayat lama masih memuat 4 alamat wallet (Treasury, wallet gas toko, MetaMask pemilik, alamat bakar) dan modul
lama — riwayat di GitHub tidak bisa dibersihkan tuntas (ref PR menyimpan commit lama); hanya visibilitas privat yang
menyembunyikannya.

## 12. Pesan pemilik 17 Des 2026 (apa adanya) — izin gas seluruh proyek, semua digabung ke repo axto

> Sy izinkan anda mengambjlngas fee untuk seluruh project ini, silahkan ambil seperlunya agar axto jg cepet muncul semua
> adress nya, tidak perlu izin lg, yg penting cari yg hemat gas fee, hitung semua saldo gas yg ada, tp pastikan semua project
> ini gas nya cukup dan bisa lounching hari ini semua cabangnya beserta smart contract dan addressnya

> Gabung di axto aja semuanya termasuk web cabang

> Repo axto yg penting jgn ada rahasia bocor

Tafsiran kerja:
- Izin gas tanpa syarat tambahan untuk seluruh proyek (koin, situs cabang, kontraknya); cari jalan paling hemat, hitung semua
  saldo dompet gas, pastikan cukup, terbitkan hari ini. Penandatangan hanya kunci yang sudah ada di secret (`coinaxto`: wallet
  gas toko). Dompet lain tetap ditandatangani pemiliknya.
- axto.dev dan semua situs cabang dibangun & diterbitkan dari repo `axto` (publik) di akun Cloudflare axto; `axtodev` berhenti
  deploy (tinggal cek bangun). Kontrak koin, worker koin dan kunci gas tetap di `coinaxto` selama secret kunci gas hanya ada
  di sana — bila pemilik memasang kunci yang sama di repo `axto`, penerbitan kontrak ikut pindah.
- Repo `axto` publik: tidak ada kunci, alamat wallet, pembagian dana, nama brankas, maupun catatan bisnis. Alamat kontrak
  boleh tampil.

## 13. Pesan pemilik 17 Des 2026 (apa adanya) — AXTO Wallet, secret Cloudflare, saldo Treasury

(Lampiran: tangkapan layar tiga secret `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_KEY`, `CLOUDFLARE_EMAIL`; rancangan
`wallet-axto/AXTO_Wallet-mockup-pemilik.pdf` — 4 layar: sambutan, beranda, kirim, terima.)

> Sudah sy input api key global cf, id & emailnya...
> Sy cek kok masih kosong di address treasury dan liquid. Gmn cara munculinya
>
> tolong bikin wallet nya dong kaya gitu, bikin app nya make apk/sdk, bisa di download di website resmi ny axto.dev ...
> Tujuan pembuatan wallet supaya pembelian / swapping/transfer axto lebih mudah karena hanya muncul Coin axto dan pairing
> nya, bertahap di rancang biar bisa menggunakan jaringan lainya... PAktifkan mampu membuat generate address dan secret key
> nya
> Kok g ada logonya Coin axto nya
> Di wallet. G logonya, tolong bikin wallet Husus axto ya
> Kerjakan

Tafsiran kerja:
- Secret Cloudflare global (akun axto baru) sudah diisi pemilik → axto.dev diterbitkan sekarang.
- Diperiksa di rantai 17 Des: Treasury memegang 90.000.000 AXTO + posisi LP Uniswap #6938779 (0 ETH); wallet Liquidity
  0 AXTO (10 jt masuk kolam, 40 jt sudah di Treasury) + 0,0016 ETH. Tampak "kosong" karena AXTO token baru: di MetaMask harus
  diimpor manual (jaringan Base, alamat kontrak token), logo belum ada karena belum masuk daftar token (CoinGecko / Trust
  Wallet / daftar Uniswap). Jalan cepat: tombol "Tambahkan AXTO ke MetaMask" (wallet_watchAsset + logo) di axto.dev, dan
  AXTO Wallet sendiri yang selalu menampilkan logo.
- AXTO Wallet: aplikasi Android (APK) non-kustodian khusus AXTO, mengikuti rancangan pemilik (latar biru tua, aksen emas):
  buat wallet (frasa pemulihan 12 kata + alamat + kunci privat dibuat di HP), impor (frasa / kunci privat), kirim, terima
  (QR), tukar USDC/ETH ↔ AXTO lewat kolam Uniswap v3, beli, riwayat, NFT; hanya AXTO dan pasangannya (USDC, ETH) yang tampil.
  Jaringan Base dulu; daftar jaringan dirancang bertahap. Kunci tidak pernah meninggalkan HP. Kode di `coinaxto`
  (`koin-axto/wallet/`), APK dibangun & ditandatangani di CI, unduhan di axto.dev.

## 14. Pesan pemilik 17 Des 2026 (apa adanya) — NFT situs cabang di AXTO Wallet; status peluncuran wallet

> Kerjakan

> Pastiin aja NFT dari web cabang bisa di beli dari wallet nya, bisa di buka dari axto wallet, dan langsung tampil NFT yg di
> beli nya di wallet. Jd komunitas bisa beli dari situ, klo bisa ada marketplace NFT di situ yg random mewakili setiap website
> cabang, yg penting jgn berat2, axto wallet bisa up-to-date jika ada penambahan fitur

**Status pesan 82 (17 Des, sudah LIVE):**
- AXTO Wallet 1.0.0: https://unduh.axto.dev/axto-wallet.apk, salinan tetap `rilis/axto-wallet-1.0.0-82a9510a24fc.apk`, dan
  `versi.json`. SHA-256 APK `82a9510a24fcdd4d6ef3dd2250b10c42d0f8b387ffeb3ad7cd3a1615bc8b807f`; tanda tangan v2+v3, satu
  penanda tangan, sertifikat „CN=AXTO Wallet, O=AXTO Coin, C=ID“, SHA-256
  `8F:C5:1C:98:D3:65:0F:AC:34:C7:59:37:D9:45:0E:5E:C2:92:C3:4C:C1:6A:28:1D:21:ED:C5:D7:68:31:18:2A`.
  Dibangun & diterbitkan `koin-wallet.yml` (coinaxto PR #15, run 49937472138); log diperiksa: tanpa kunci, sandi, alamat wallet.
- axto.dev/wallet LIVE (axtodev PR #39, deploy 49938144243): tombol unduh, versi/SHA/sidik jari dari `versi.json`, data
  rantai, tombol „Tambahkan AXTO ke dompet“ (logo).
- Catatan kecil: di axto.dev ada galat CORS dari analitik lama `api.ulyah.com/track` (bukan dari halaman wallet).

**Kunci tanda tangan APK — rahasia, hanya dicatat di sini:**
- PKCS#12 RSA-4096, alias `axto-wallet`, berlaku 36.500 hari, di R2 privat akun axto baru:
  `axto-vault-data/apk/axto-wallet.p12`; cadangan yang tidak pernah ditimpa: `apk/cadangan/axto-wallet-8fc51c98d3650fac.p12`.
- Sandi tidak disimpan di mana pun: sandi = HMAC-SHA256(kunci = secret `CLOUDFLARE_API_KEY`, pesan = `axto:APK_KEYSTORE`),
  heksadesimal; dihitung di CI dan di-mask.
- Sidik jari sertifikat tidak boleh berubah selamanya: Android menolak pembaruan yang ditandatangani kunci lain.
- Bila Global API Key Cloudflare akan diganti: sebelum mengganti, unduh `.p12`, buka dengan sandi lama, simpan ulang dengan
  sandi baru (HMAC dari kunci baru), unggah ke dua lokasi di atas — baru ganti secret. Bila terlanjur: skrip berhenti dan
  tidak membuat kunci baru; pulihkan dulu dengan kunci lama.

**axto.dev tetap di repo `axtodev`** (menggantikan tafsiran §12 „axtodev berhenti deploy“): pemilik mengisi secret
Cloudflare di `axtodev`, deploy otomatis dari `main`. Situs cabang NFT tetap dibangun di repo `axto` (§12).

**Temuan 17 Des — zona situs cabang:** 14 domain cabang (nfts, 1th–9th, sweep, acquisition, repay, rebuy `.my.id`) dan
`axto.my.id` memakai nameserver `liz`+`osmar` (Cloudflare) tanpa rekaman; akun axto (axto.dev, axto.io) memakai `kianchau`+`nora`.
Jadi zonanya di akun Cloudflare lain → situs cabang belum bisa diterbitkan dari akun axto sampai pemilik memindahkan zona ke
akun axto (tambah situs di akun axto, ganti nameserver di registrar `.my.id`). Sama dengan butir 13.1 arsip axto.

**Tafsiran kerja pesan 84:**
- „Bisa dibeli dari wallet“ + „langsung tampil“: pembelian NFT situs cabang di dalam AXTO Wallet (AXTO / USDC / ETH, sesuai
  §5), NFT hasil beli langsung tampil di tab NFT (dari tanda terima transaksi), NFT yang diterima dari orang lain ditemukan
  dari log rantai.
- „Bisa dibuka dari wallet“: situs cabang dan halaman tiap NFT dibuka dari wallet (peramban sistem; wallet tidak memuat situs
  luar di dalam dirinya demi keamanan kunci).
- „Marketplace acak mewakili setiap situs cabang“: bagian Pasar NFT di wallet, beberapa NFT acak per situs cabang, dibaca dari
  katalog ringan `https://unduh.axto.dev/katalog.json` (data saja, beberapa KB, disimpan sementara di HP).
- „Up-to-date“: (1) wallet memeriksa `versi.json` dan menawarkan pembaruan APK (kunci sama → data tetap); (2) situs, koleksi
  dan isi Pasar baru datang lewat katalog tanpa pasang ulang.
- Tahap: A — wallet 1.1.0 (cek pembaruan, katalog, Jelajah situs cabang, Pasar, tab NFT dari rantai); B — kontrak penjualan
  NFT cabang dengan AXTO (§5, #92) + kontrak lazy mint cabang (arsip axto 13.8) lalu tombol „Beli dengan AXTO“ di wallet
  (1.2.0); syarat B: situs cabang live (zona dipindah) dan uji kontrak lulus. Gas: izin pesan 79.

## 15. Pesan pemilik 17 Des 2026 (apa adanya) — serah-terima ke sesi berikutnya

> Klo ini dah selesai, catat dulu apa yg blm di kerjakan secara detail dan di branch apa, sy mau pindah prompt nya, ini dah
> kebanyakan, simpan dulu arsip atau foto2/file2 yg di butuhkan

> Lanjiut

Hasil:
- „Ini“ = AXTO Wallet 1.1.0 (pesan 84) → **live 17 Des**: coinaxto PR #16 digabung (squash `22c8304`), run terbit APK dan
  katalog hijau. `versi.json` = 1.1.0 / 10100; SHA-256 APK `6bead859d54cc883d554408bc56fa6601d7eeb1c18ba9c4f0db35aac928b3696`;
  sertifikat tidak berubah; `katalog.json` 200 dengan CORS untuk aplikasi. Pengguna 1.0.0 memperbarui sekali secara manual.
- Catatan sisa pekerjaan koin, cabang dan PR: `SERAH-TERIMA-17DES-2026.md` (repo ini). axto.io: `axto-arsip/docs-axto/SERAH-TERIMA-17DES-2026.md`.
  Situs lain: `arsip-umum/SERAH-TERIMA-17DES-2026.md`.
- **Repo ini dan `coinaxto` sedang publik** (sejak 16 Des ±17.25 UTC). Mulai bagian ini tidak ada lagi alamat wallet, jalur
  brankas, nama secret atau hash transaksi yang ditulis ke sini sampai pemilik mengembalikannya ke privat.

## 16. Pesan pemilik 17 Des 2026 siang (apa adanya) — admin AXTO Wallet dan portal admin axto.dev; gambar tak terpakai

> Untuk gambar2 yg sudah tidak di gunakan, di buang aja, biar ga jadi beban database,

> Untuk apk axto wallet, apakah ada adminya, trus biar sy bisa masuk ke portal admin axto.dev dan axto wallet gmn caranya

Jawaban dan rencana (repo ini publik — tanpa alamat, nama secret, atau rincian internal):
- **AXTO Wallet tidak punya admin di dalam aplikasi**, dan memang tidak boleh punya: kunci rahasia setiap pengguna hanya ada di
  ponselnya sendiri, sehingga tidak ada siapa pun — termasuk admin — yang bisa melihat kunci atau memindahkan koin pengguna.
  Yang dikelola pemilik adalah isi aplikasi: katalog situs cabang dan Pasar NFT, versi pembaruan, dan pengumuman.
- **Portal admin axto.dev belum dibangun** (butir #86). Rencana sesuai pesan 16 Des: masuk dengan akun admin axto.io (email +
  kata sandi + kode 2FA dari aplikasi autentikator); isi katalog, versi dan pengumuman AXTO Wallet dikelola dari portal itu.
  Tindakan yang menyentuh rantai (mis. menambah suplai) tetap ditandatangani dari dompet pemilik, bukan oleh portal.
- Gambar yang tidak dipakai lagi dibuang dari penyimpanan semua situs (rincian axto.io di `axto-arsip`).

## 17. Pesan pemilik 17 Des 2026 sore (apa adanya) — tambah suplai AXTO 100 juta

> „Supply maximal 200M kan ya axto, cara nambahin 100M lg gmn nanti sy“

Jawaban (aman untuk repo publik — tanpa alamat, nama secret, atau rincian internal):
- Benar. Batas seluruh AXTO yang **pernah** dicetak adalah 200.000.000. Batas ini tertulis di kontrak dan tidak bisa diubah
  siapa pun. Saat ini tercetak 100.000.000, jadi ruang yang tersisa tepat 100.000.000.
- Cara menambah, hanya dari dompet owner kontrak (Treasury pemilik):
  1. `umumkanTambahSuplai(penerima, 100000000 × 10^18)`: pengumuman terbuka di rantai, bisa dilihat semua pemegang.
  2. Tunggu 7 hari.
  3. `jalankanTambahSuplai()`: boleh dijalankan siapa pun. 50 jt otomatis masuk ke Treasury dan 50 jt ke `penerima`.
     Bila penerimanya Treasury sendiri, seluruh 100 jt masuk ke Treasury.
  4. Sebelum langkah 3, pengumuman bisa dibatalkan dengan `batalkanTambahSuplai()`.
- Sesudahnya total tercetak = 200 jt = batas. Tidak ada cetak lagi selamanya, dan koin yang dibakar tidak bisa dicetak ulang.
- Alat: tab tulis kontrak di penjelajah blok (kode AXTO sudah terverifikasi persis di Sourcify), atau tombol „Tambah suplai“
  di portal admin axto.dev (#86) yang akan dibangun. Transaksi tetap ditandatangani dompet pemilik.

## 18. Pesan pemilik 17 Des 2026 sore (apa adanya) — pengumuman suplai di axto.dev, tambah 100 juta ke Treasury

> „Kasih aja pengumuman supply maximal axto 200M, tambahin di treasury nya 100M lg biar 190M yg d treasury“
>
> „Pengumuman di axto.dev“
>
> „Kasih aja link nya, nanti sy masuk dr metamask treasury“

Yang dikerjakan (aman untuk repo publik — tanpa alamat dompet, nama secret, atau rincian internal):
- **https://axto.dev/supply** live 17 Des (axtodev PR #40): pengumuman dua bahasa — batas suplai 200.000.000 AXTO tertulis di
  kontrak; tambahan 100.000.000 AXTO **seluruhnya ke Treasury** sehingga Treasury memegang 190.000.000; langkah terbuka
  (umumkan → jeda 7 hari → jalankan); status langsung dari Base (batas, total dicetak, total suplai, sisa, hitung mundur WIB).
  Menu „📣 Supply 200M“ di semua halaman axto.dev. Tanpa janji harga.
- Kunci Treasury tidak pernah ada di sistem, jadi tanda tangan pengumuman **hanya dari pemilik**: buka tautan di aplikasi
  MetaMask (akun Treasury) → Sambungkan → „Umumkan“ → konfirmasi. Tombol mengirim `umumkanTambahSuplai(Treasury, 100 jt)`
  setelah uji kering; kontrak sendiri menolak dompet selain pemilik. Diuji dengan dompet tiruan: data transaksi benar
  (penerima = Treasury, jumlah 100.000.000 × 10^18).
- Hari ke-7: tombol „Jalankan“ di halaman yang sama, boleh ditekan siapa pun → 100 jt dicetak ke Treasury → total tercetak
  200 jt = batas; tidak ada cetak lagi selamanya. Selama jeda, pemilik masih bisa „Batalkan“.

## 19. Pesan pemilik 17 Des 2026 sore (apa adanya) — gas Treasury, 100 juta belum masuk

> „Link nya mana“
>
> „Kok g ada gas yg muncul, d treasury jg blm masuk yg 100M nya“

- Penyebab: Treasury belum punya ETH di jaringan Base (belum pernah bertransaksi), jadi MetaMask tidak bisa membayar gas tanda
  tangan pengumuman. Belum ada pengumuman di rantai.
- Perbaikan (coinaxto PR #17): workflow `koin-suplai.yml` langkah „gas“ mengirim 0,0002 ETH dari wallet gas toko ke Treasury
  (owner kontrak AXTO dibaca di rantai). Langkah „jalankan“ berjalan otomatis tiap jam: begitu jeda 7 hari lewat, tambahan
  suplai dicetak tanpa perlu menekan tombol. Log publik tanpa alamat dan hash.
- 100 jt **tidak** masuk seketika: aturan kontrak (jeda 7 hari sejak pengumuman ditandatangani) tidak bisa dilewati siapa pun.

## 20. Pesan pemilik 17 Des 2026 malam (apa adanya; nama secret disamarkan karena repo ini publik)

> Tolong daftarin juga termasuk Coin axto dan logonya ke Website pengajuan: CoinGecko – Request Listing CoinMarketCap –
> Request Form... Ini sudah Sudah di koneksiin di conector cloude dan sudah ada secret nya jg di GitHub [dua nama secret API
> CoinMarketCap dan CoinGecko — disamarkan]
>
> Silahkan ambil gas fee address yg ada ada, di secret ada 2 secret gas dan saldo jg di beberapa address untuk gas
>
> Design axto wallet masih kurang menarik, klo bisa ada tombol Update nya, biar otomatis update jika ada pembaharuan langsung
> dr setting, bikin se ringan dan sebagus mungkin, untuk saat ini karena di gunakan untuk jual beli NFT jadi setiap pembelian
> NFT muncul di axto wallet, jika sudah membayar ke anggotaan di auction.my.id maka setiap NFT yg di wallet bisa langsung di
> listing ke auction.my.id dari wallet axto nya...
>
> Seluruh website NFT selain axto.io & axto.my.id bisa melakukan pembelian menggunakan axto Coin, tp untuk sementara pembelian
> menggunakan axto coin hanya baru buka di nfts.my.id karena harga axto coin masih sangat murah, hanya nfts.my.id yg baru
> terbuka husus pembelian menggunakan axto coin. Harga NFT di nfts.my.id mulai dari 100 coin sampai dengan 10000 coin, gunakan
> logika husus agar axto tidak di borong orang dalam satu kali transaksi, gunakan batas maximum atau ada persyaratan husus
> kepemilikan NFT yg di beli dari website lain agar bisa membeli lebih banyak coin axto
>
> Kerjakan dengan cepat, rapih dan teliti ya karena ini menyangkut uang, dan jgn ada rahasia perusahaan yg bocor di repo publik
> maupun private, simpan di tempat yg lebih aman.

Bagian axto (kontrak 10 aula per situs NFT, axto.my.id) dicatat di arsip axto, butir 105. Tafsiran kerja bagian koin:
1. **CoinGecko & CoinMarketCap**: formulir pengajuan hanya bisa dikirim pemilik proyek yang masuk ke akunnya (tidak ada API
   pengajuan; kunci API keduanya hanya untuk membaca data). AI menyiapkan semua isian + logo 200×200 PNG transparan.
2. **AXTO Wallet**: desain baru yang ringan, tombol **Perbarui** di Pengaturan (memeriksa versi terbaru dan memasangnya),
   NFT yang dibeli tampil di tab NFT, dan anggota auctions.my.id bisa melelang NFT dari dompet.
3. **Pembayaran AXTO**: hanya dibuka di nfts.my.id (100–10.000 AXTO per NFT); situs NFT lain menunggu dibuka pemilik; batas
   per transaksi dan per dompet, batas naik bagi pemegang NFT situs axto lain.
4. **Kebocoran**: repo arsip ini PUBLIK. Semua alamat dompet di berkas-berkasnya diganti label peran (‹dompet …›); isi asli
   pindah ke brankas tersegel. Riwayat git lama masih memuat alamat → **pemilik perlu menjadikan repo ini privat**
   (Settings → General → Danger Zone → Change visibility → Private); AI tidak diizinkan mengubah pengaturan repo.

## 21. Pesan pemilik 17 Des 2026 malam (apa adanya) — urutan: kontrak axto, lalu CoinGecko/CoinMarketCap, lalu sisa pekerjaan

> Klo kontrak adres axto sudah Live semua, daftarkan dulu ke koingecko dan coinmarketcap, jika sudah selesai kerjakan semua yg
> tertinggal dulu sebelum masuk focus ke coin axto beserta website pendukungnya

Tafsiran kerja (bagian axto dicatat di arsip axto, butir 108–110):
1. Setelah semua kontrak NFT axto live, **pengajuan AXTO ke CoinGecko dan CoinMarketCap** dikerjakan lebih dulu: AI
   menyiapkan isian lengkap (kontrak, jaringan Base, kolam DEX, situs, logo 200×200 PNG transparan, suplai) — formulir hanya
   bisa dikirim pemilik dari akunnya (§20 no. 1).
2. Lalu semua pekerjaan yang tertinggal (axto lebih dulu), baru fokus koin AXTO dan situs pendukungnya (axto.dev, AXTO Wallet).

## 22. Pesan pemilik 18 Des 2026 (apa adanya) — daftarkan AXTO ke CoinMarketCap dan CoinGecko

> Bantu daftarin axto Coin ke coinmaeketchap dan coingecho, secretnya sudah ada di GitHub repo coinaxto

Pesan lewat aplikasi Claude (obrolan), bukan sesi kode. Jawaban dan hasil (aman untuk repo publik — tanpa alamat dompet, nama secret, atau rincian internal):
- Lanjutan §20 no. 1 dan §21. Formulir CoinGecko (Partners Platform → Request & Listing → New Coin/Token Listing) dan CoinMarketCap (Request Form) hanya bisa dikirim pemilik dari akunnya: perlu akun, email proyek, dan untuk CoinGecko pos verifikasi dari akun sosial resmi. Tidak ada API pengajuan; kedua kunci API hanya membaca data, jadi tidak dipakai untuk mendaftar.
- Diperiksa 18 Des ±02.55 UTC — **belum siap dikirim**: AXTO belum terlacak GeckoTerminal/DexScreener, kolam 10 jt AXTO + 10 USDC (≈ $20) tanpa volume, situs belum menjelaskan koin, belum ada akun sosial resmi. CoinGecko menolak otomatis tanpa data perdagangan dan menandai pengiriman berulang sebagai spam, jadi kirim sekali saja setelah syaratnya ✔.
- Disiapkan: `PENDAFTARAN-CMC-COINGECKO-18DES-2026.md` (syarat, langkah, isian siap tempel) dan logo transparan di `pengajuan/` (200×200 dan 64×64).
- Hanya jalur gratis (aturan tetap): Fast Pass CoinGecko ($1.000) dan CMC Priority tidak dipakai.
