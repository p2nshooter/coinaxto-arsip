# Pengajuan AXTO ke CoinGecko dan CoinMarketCap — isian siap tempel (18 Des 2026)

> ⚠ Repo ini **PUBLIK**. Berkas ini hanya memuat informasi publik: alamat kontrak token dan kolam, tautan, dan angka yang bisa
> dicek siapa pun. Alamat dompet Treasury/Team/Burn, nama secret, dan data internal **tidak** ditulis di sini — isi langsung ke
> formulir dari brankas.

Perintah pemilik: `PERINTAH-16DES-2026.md` §20, §21 dan §22. Hanya jalur **gratis** (aturan tetap): Fast Pass CoinGecko
($1.000 per permintaan) dan CMC Priority tidak dipakai. Formulir hanya bisa dikirim pemilik dari akunnya sendiri; tidak ada API
pengajuan dan kedua kunci API di `coinaxto` hanya membaca data.

## 1. Kirim sekali, setelah semua baris ini ✔

CoinGecko menolak otomatis permintaan yang tokennya belum punya data perdagangan, dan pengiriman berulang ditandai spam
([penjelasan](https://support.coingecko.com/articles/3623992280-why-are-newer-projects-listed-before-mine),
[kriteria](https://support.coingecko.com/articles/5547344066-why-is-my-token-not-listed-on-Coingecko)). Likuiditas yang tidak
terkunci ditandai risiko „rug-pull“. CoinMarketCap menilai volume perdagangan, minat komunitas, tim, dan kecocokan produk-pasar
([panduan CMC](https://support.coinmarketcap.com/hc/en-us/articles/360043659351)).

Diperiksa 18 Des 2026 ±02.55 UTC:

| | Syarat | Keadaan |
|---|---|---|
| ✔ | Token di Base | AXTO, 18 desimal, suplai tercetak 100.000.000 (dibaca di rantai) |
| ✔ | Kolam DEX | Uniswap v3 AXTO/USDC 1 %: 10.000.000 AXTO + 10 USDC (≈ $20) |
| ✗ | Terlacak GeckoTerminal / DexScreener | belum: GeckoTerminal 404, DexScreener tanpa pair |
| ✗ | Volume dan likuiditas nyata | belum ada volume; likuiditas ±$20 |
| ? | Likuiditas terkunci | belum ada bukti kunci (rancangan: opsional, disarankan) |
| ✗ | Situs resmi menjelaskan koin | beranda axto.dev masih artikel developer; koin hanya di `/supply` dan `/wallet` |
| ✗ | Akun sosial resmi | belum ada tautan di situs; CoinGecko meminta pos verifikasi dari akun resmi proyek |
| ? | Email proyek di domain sendiri | diisi pemilik |
| ⚠ | Suplai final | 100 jt tercetak; +100 jt diumumkan di axto.dev/supply (jeda 7 hari) — selesaikan dulu agar angka di formulir tidak berubah |
| ✔ | Kode kontrak terbuka | Sourcify: kode sumber cocok persis (diperiksa 18 Des) |

Cek ulang tiga baris pertama dengan tautan di §3 tepat sebelum mengirim.

## 2. Langkah yang hanya bisa dilakukan pemilik

**CoinGecko** (gratis, tinjauan ±5 hari)
1. Buat akun di coingecko.com dengan email proyek.
2. Dari akun sosial resmi proyek (mis. X) yang ditautkan di situs, tulis pos bahwa AXTO akan diajukan ke CoinGecko; sertakan tautan GeckoTerminal.
3. coingecko.com → paling bawah → **Request Form** (Partners Platform) → tab *Request & Listing* → **New Coin/Token Listing** → pilih jalur gratis.
4. Isi dengan §3, unggah logo 200×200, kirim, catat Request ID.
5. Balas pos verifikasi dengan Request ID itu. Jangan kirim ulang.

**CoinMarketCap** (gratis)
1. Buat akun di coinmarketcap.com dengan email proyek.
2. support.coinmarketcap.com → **Request Form** → opsi menambah cryptocurrency/token baru (bukan *exchange*).
3. Isi dengan §3. Daftar dompet yang dikecualikan dari suplai beredar diisi langsung dari brankas, tidak lewat repo.
4. Kirim sekali; jawaban datang lewat email formulir. Token yang hanya ada di DEX bisa muncul sendiri di DexScan CMC sebagai „belum terverifikasi“ — itu belum listing penuh.

## 3. Isian siap tempel (nilai kolom formulir, bahasa Inggris)

| Kolom | Isi |
|---|---|
| Name / Symbol | AXTO / AXTO |
| Blockchain | Base (chain ID 8453) |
| Contract address | `0xa9c94851F7eF17217326287DC7827966e4d14d55` |
| Standard / decimals | ERC-20 / 18 |
| Total supply | 100,000,000 minted today; maximum supply 200,000,000 is fixed in the contract (https://axto.dev/supply) |
| Circulating supply | diisi pemilik sesuai definisi formulir (tidak termasuk dompet proyek/terkunci); jangan melebihi yang benar-benar beredar |
| Official website | https://axto.dev |
| Block explorer | https://basescan.org/token/0xa9c94851F7eF17217326287DC7827966e4d14d55 |
| Verified source | https://repo.sourcify.dev/8453/0xa9c94851F7eF17217326287DC7827966e4d14d55 |
| Market | Uniswap v3 on Base, pair AXTO/USDC (1 % fee), pool `0x287091682AB00C0bD59099Fb1f1f2EfD8132eD99` — https://basescan.org/address/0x287091682AB00C0bD59099Fb1f1f2EfD8132eD99 |
| Swap link | https://app.uniswap.org/swap?chain=base&inputCurrency=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913&outputCurrency=0xa9c94851F7eF17217326287DC7827966e4d14d55 |
| GeckoTerminal / DexScreener | https://www.geckoterminal.com/base/pools/0x287091682AB00C0bD59099Fb1f1f2EfD8132eD99 · https://dexscreener.com/base/0x287091682AB00C0bD59099Fb1f1f2EfD8132eD99 |
| Wallet | https://axto.dev/wallet (AXTO Wallet, non-custodial, Android) |
| Whitepaper / docs | belum ada — tulis satu halaman „Tentang AXTO“ di axto.dev lalu tautkan |
| X / Telegram / contact email / team | diisi pemilik (belum ada di repo) |
| Logo | `pengajuan/logo-axto-coingecko-200.png` (200×200) · `pengajuan/logo-axto-coinmarketcap-64.png` (64×64); ukuran persis yang diminta formulir dicek saat mengunggah |
| Category / tags | Utility token · Base ecosystem |

**Short description (≤ 200 characters)**
> AXTO is an ERC-20 utility token on Base. Its maximum supply of 200,000,000 is fixed in the contract. Trade it on Uniswap v3 and hold it in the non-custodial AXTO Wallet.

**Long description**
> AXTO is a digital utility token on Base (ERC-20, 18 decimals). Vision: connect creativity, technology and digital ownership through one ecosystem. The token contract is open source and verified; its maximum supply of 200,000,000 is written in the contract, and any further minting is announced on-chain with a 7-day waiting period (see axto.dev/supply). AXTO trades against USDC in a Uniswap v3 pool on Base and can be held in AXTO Wallet, a non-custodial Android wallet. Crypto-assets carry a very high level of risk; this description is not investment advice and promises no price or return.

**Jangan ditulis di formulir** (aturan repo ini, `TOKENOMIKA-AXTO.md` §2 dan §6): janji harga naik atau keuntungan; staking, hadiah BTC,
affiliate, presale dan buyback lama (dicabut); „pembayaran NFT dengan AXTO“ sebelum nfts.my.id benar-benar live; koin di dompet Burn
disebut „terbakar“ sebelum `burn()` dipanggil.

## 4. Urutan sebelum mengirim

1. Pair harus terlacak di GeckoTerminal/DexScreener (biasanya setelah transaksi pertama di kolam). Jangan membuat volume buatan —
   keduanya menandai *wash trading*. Gas memakai izin pemilik yang berlaku.
2. Kunci posisi likuiditas (atau jelaskan mengapa belum) — `TOKENOMIKA-AXTO.md` §7 langkah 4.
3. Halaman „Tentang AXTO“ di axto.dev: apa itu AXTO, kontrak, suplai, tautan BaseScan/DEX/wallet, catatan risiko, kontak.
4. Akun sosial resmi + tautkan di situs; siapkan email proyek.
5. Selesaikan keputusan suplai (+100 jt), catat angka final.
6. Semua ✔ → kirim CoinGecko, lalu CoinMarketCap (masing-masing sekali).

## 5. Bukti pemeriksaan (18 Des 2026 ±02.55 UTC)

- Rantai (RPC publik Base): nama/simbol AXTO, desimal 18, totalSupply 100.000.000; kolam memegang 10.000.000 AXTO dan 10 USDC.
- GeckoTerminal API: kolam dan info token 404 · DexScreener API: tanpa pair · CoinGecko API (per kontrak): „coin not found“.
- axto.dev: beranda = artikel developer; `/supply` dan `/wallet` ada dan memuat tautan BaseScan, Sourcify, Uniswap, DexScreener.
- Aturan resmi: [CoinGecko Request Form](https://support.coingecko.com/hc/en-us/articles/7291312302617) ·
  [CoinMarketCap: formulir online satu-satunya jalur](https://support.coinmarketcap.com/hc/en-us/articles/360043659351).
