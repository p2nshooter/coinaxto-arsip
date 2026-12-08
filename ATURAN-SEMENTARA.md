# AXTO Coin — aturan sementara (pemilik, 8 Des 2026)

Pemilik, 8 Des 2026: „Catet ini dan taro di repo coinaxto-arsip untuk deploy di repo axto.dev di repo axtodev.. Ini untuk
rules sementara“. Berkas ini PRIVAT. Yang boleh tampil di axto.dev hanya bagian „Ketentuan publik“ di bawah; alamat wallet,
pembagian pembayaran dan bagian owner tidak pernah ditulis ke `axtodev` (publik) atau ke situs.

## 1. Teks pemilik (apa adanya)

> Coin AXTO adalah koin komunitas dengan berbagai macam keuntungan jika memilikinya.
>
> Supply 100M
> 50M di perdagangkan sebelum dex. Presale
> 50M Reward Staking dan Langsung Burning saat reward di cairkan, sisa yg tidak terpakai langsung masuk adress team dan akan
> di release bertahap selama 5 thn
>
> Promo2 AXTO.IO SEBELUM DEX
>
> **Staking AXTO Short Time:** Reward 3,6% APR atau 0,3% per bulan dan Reward bisa di WD harian ke wallet dan bisa di
> cairkan Coin Axto menjadi USDC harian di kurangin 5% fee platform dan staking bisa di batalkan kapan pun.
> Hanya Coin Axto Hasil Staking yg bisa di cairkan harian, Coin Axto utama jika di cairkan sebelum dex di potong 50%.
>
> Keuntungan Menjadi Affiliate dan mendapatkan pasife income member yg di ajak.
> Affiliate mendapatkan 10% dari reward member staking di level 1
> Affiliate mendapatkan 5% dari reward member staking di level 2
> Affiliate mendapatkan 1% dari reward member staking di level 3 sampai 10
>
> **Staking Coin Axto Long Time:** Reward APR 4% Hold Coin 3 bln · Reward APR 4,5% Hold Coin 6 bln · Reward APR 5% Hold
> Coin 1thn
>
> Reward Tanpa Syarat dan langsung bisa klaim reward nya Manual dengan mengisi address BTC terlebih dahulu:
> Staking 500.000 Coin Axto Pribadi Selama 1thn Penuh, Reward 1 BTC + Reward APR 5% dan bisa di cairkan harian
> Staking 1.000.000 Coin Axto Pribadi Selama 1thn Penuh, Reward 2 BTC + Reward APR 5% dan bisa di cairkan harian
> Staking 2.000.000 Coin Axto Pribadi Selama 1thn Penuh, Reward 5 BTC + Reward APR 5% dan bisa di cairkan harian
>
> Batalkan penjualan lewat Coin axto di opensea, cukup transaksi nya lewat wallet dan axto.dev, ambil gas fee pembatalanya
> dari saldo ETH yg masih ada
>
> Address Bank Axto 50M : 0x6918A3C9a58E71B3bca993e8cDD2630D2DDB6469
> Address Bank Presale 50M: 0x114aa45B77f06C07B6Ee0aB03F89FAdaCDc6614C
> Address Team Hold 5 Thn : 0xeef8b1c3BDE202A77Fe3B24d1f43EbA10498a94c
> Address Payment Axto Coin Make USDC & ETH Jaringan Base : 0x1FE3c56790Af4acAaf4Db9Bb83F1Bb72F031D6b4
>
> Pembayaran langsung di Bagi Ke 2 Address ini
> Address Buy Back 50% Sebelum Dex : 0x1FE3c56790Af4acAaf4Db9Bb83F1Bb72F031D6b4
> Address Payment OWNER YG 50% NYA : 0x61A0CD9c14EDF48948E39144cc5d8aB4e8A17c62
>
> Syarat BuyBack:
> 1. BuyBack Hanya berlaku sebelum 18 Bukan [Bulan] sejak awal membeli Coin Axto Community
> 2. Jika sudah melebihi 18 Bulan maka hanya bisa di cairkan saat dex di buka.
>
> Kasih note dengan bahasa yg elegan bahwa investasi crypto sangat berisiko tinggi

## 2. Ringkasan terstruktur (untuk membangun)

### Pasokan — 100.000.000 AXTO
| Bagian | Jumlah | Alamat (Base) | Catatan |
|---|---|---|---|
| Presale (diperdagangkan sebelum DEX) | 50.000.000 | Bank Presale 0x114aa45B77f06C07B6Ee0aB03F89FAdaCDc6614C | dijual lewat wallet & axto.dev saja |
| Reward staking | 50.000.000 | Bank Axto 0x6918A3C9a58E71B3bca993e8cDD2630D2DDB6469 | reward yang dicairkan langsung dibakar; sisa yang tak terpakai → Team |
| Team (sisa reward) | — | Team Hold 0xeef8b1c3BDE202A77Fe3B24d1f43EbA10498a94c | dilepas bertahap selama 5 tahun |

### Pembayaran presale
- Hanya USDC dan ETH di jaringan Base. Alamat pembayaran: 0x1FE3c56790Af4acAaf4Db9Bb83F1Bb72F031D6b4.
- Setiap pembayaran langsung dibagi dua dalam transaksi yang sama:
  - 50 % → Buyback 0x1FE3c56790Af4acAaf4Db9Bb83F1Bb72F031D6b4 (sama dengan alamat pembayaran — dicatat sesuai teks pemilik);
  - 50 % → Owner 0x61A0CD9c14EDF48948E39144cc5d8aB4e8A17c62.
- Penjualan AXTO Coin di OpenSea DIBATALKAN; transaksi hanya lewat wallet dan axto.dev. Gas pembatalan diambil dari saldo
  ETH wallet penjual yang masih ada.

### Buyback sebelum DEX
- Coin AXTO utama (hasil presale) yang dicairkan sebelum DEX dibayar 50 % dari harga beli.
- Berlaku hanya selama 18 bulan sejak pembelian pertama. Lewat 18 bulan: hanya bisa dicairkan setelah DEX dibuka.

### Staking Short Time
- 3,6 % APR (0,3 % per bulan). Reward bisa ditarik (WD) harian ke wallet.
- Reward bisa dicairkan harian menjadi USDC, dipotong 5 % biaya platform. Staking bisa dibatalkan kapan pun.
- Hanya AXTO hasil staking (reward) yang bisa dicairkan harian; AXTO utama mengikuti buyback (potong 50 % sebelum DEX).

### Staking Long Time
| Masa tahan | APR |
|---|---|
| 3 bulan | 4 % |
| 6 bulan | 4,5 % |
| 1 tahun | 5 % |

### Hadiah BTC staking pribadi 1 tahun penuh (plus APR 5 %, reward bisa dicairkan harian)
| Staking pribadi | Hadiah |
|---|---|
| 500.000 AXTO | 1 BTC |
| 1.000.000 AXTO | 2 BTC |
| 2.000.000 AXTO | 5 BTC |
Klaim manual setelah member mengisi alamat BTC terlebih dahulu; „tanpa syarat“ lain.

### Affiliate (dari reward staking member yang diajak)
| Level | Bagian |
|---|---|
| 1 | 10 % |
| 2 | 5 % |
| 3 – 10 | 1 % per level |

### Catatan risiko (wajib tampil, bahasa elegan)
- ID: „Aset kripto adalah instrumen berisiko sangat tinggi. Nilainya dapat naik maupun turun tajam, bahkan hilang
  seluruhnya, dan kinerja masa lalu bukan jaminan hasil di masa depan. Program, imbal hasil dan hadiah dapat berubah
  mengikuti keadaan pasar dan ketentuan yang berlaku. Ikutlah hanya dengan dana yang siap Anda tanggung risikonya, pahami
  setiap ketentuan, dan bila perlu mintalah nasihat penasihat keuangan yang independen.“
- EN: “Crypto-assets carry a very high level of risk. Their value can rise or fall sharply, or be lost entirely, and past
  performance is no guarantee of future results. Programmes, yields and rewards may change with market conditions and
  applicable rules. Take part only with funds whose risk you are prepared to bear, understand every term, and where
  appropriate seek independent financial advice.”

## 3. Tafsiran dan hal yang dicatat untuk pembangunan
1. „18 Bukan“ dibaca „18 Bulan“.
2. Alamat pembayaran dan alamat buyback sama (0x1FE3…6B4) — dicatat apa adanya.
3. Affiliate dibaca sebagai tambahan dari pool reward staking (bukan potongan reward member): maks. 10 + 5 + 8 × 1 = 23 %
   dari reward member, dibayar dari Bank Axto 50M.
4. Pembakaran: AXTO reward yang dicairkan (ditarik/ditukar USDC) dibakar dari pool reward.
5. Kontrak voucher lama `AxtoCoinVoucher` 0xA124…81e0 menjalankan aturan lama yang tidak bisa diubah (bayar koin apa pun,
   titipan 50 % di kontrak, tanpa batas 18 bulan). Aturan sementara ini butuh kontrak baru di `coinaxto` (privat):
   presale USDC/ETH Base dengan bagi 50/50 langsung, buyback 18 bulan, staking short/long, affiliate 10 level, pembakaran,
   vesting Team 5 tahun, klaim hadiah BTC manual. Pembeli lama tetap dilayani kontrak lama.
6. Auto-listing OpenSea `koin-terbit.yml` sudah tidak berjalan (berkasnya kini di `coinaxto/koin-axto/.github/workflows/`,
   di luar folder workflow aktif). Listing yang masih ada dibatalkan dari wallet penjual (lihat `coinaxto`).

## 4. Ketentuan publik (boleh tampil di axto.dev)
Pasokan 100 jt (50 jt presale, 50 jt reward staking + pembakaran, sisa ke Team dengan pelepasan 5 tahun), bayar USDC/ETH di
Base lewat wallet & axto.dev, buyback 50 % sebelum DEX selama 18 bulan, staking short/long dan APR-nya, hadiah BTC, affiliate
10 level, biaya platform 5 % pencairan USDC, catatan risiko. TIDAK tampil: alamat wallet mana pun, pembagian 50 % ke owner,
nama/rincian internal.
