# Tokenomika AXTO — rancangan logika kontrak (16 Des 2026)

Berkas PRIVAT. Menjawab pesan pemilik 16 Des 2026: „Tolong bantu bikin logika smart kontraknya agar harga Coin axto cepat naik,
cara tambah supply nya dll, tp tahan di owner 50% dari supply“. Angka di bawah dihitung, bukan perkiraan.

## 1. Batas yang jujur

- Harga AXTO di DEX = USDC di kolam ÷ AXTO di kolam. Naik **hanya** bila pembelian lebih besar dari penjualan. Kontrak tidak
  bisa memaksa harga naik.
- Kolam awal 10 USDC + 10.000.000 AXTO (1 AXTO = $0,000001), rentang penuh, fee 1 % (rumus x·y = k):

  | Kejadian | Harga sesudahnya | Keterangan |
  |---|---|---|
  | orang membeli 5 USDC | ×2,24 | |
  | orang membeli 10 USDC | ×3,96 | |
  | orang membeli 100 USDC | ×119 | |
  | menjual 1.000.000 AXTO | −17 % | penjual hanya menerima ±0,90 USDC |
  | menjual 10.000.000 AXTO | −75 % | penjual hanya menerima ±4,97 USDC |

  Kolam kecil membuat harga cepat naik **dan** cepat turun. Nilai pasar penuh (FDV) di pelacak harga bisa tampak besar,
  tetapi uang nyata hanya sebanyak USDC di kolam; koin pemilik tidak bisa dicairkan melebihi itu.
- **Tidak dibangun** (penipuan terhadap pembeli, dan otomatis dicap „scam/honeypot“ oleh pemindai token yang dipakai dompet,
  agregator DEX dan penjelajah blok — GoPlus, Token Sniffer, De.Fi, Honeypot.is — sehingga AXTO tidak akan ditampilkan):
  blokir jual, pajak jual tinggi atau bisa diubah, blacklist, jeda transfer, cetak koin tersembunyi, volume palsu (jual-beli
  sendiri dari banyak dompet), janji harga naik atau keuntungan di situs.

## 2. Mesin kenaikan harga yang sah (semua terlihat di rantai)

1. **Permintaan nyata** — NFT di situs cabang bisa dibayar AXTO tanpa fee platform 1 % (aturan pemilik). Pembeli harus
   membeli AXTO di DEX dulu → tekanan beli setiap ada penjualan NFT.
2. **Bagian Burn** — 1 % dari harga NFT yang dibayar AXTO. Pembaruan 17 Des: kontrak aula situs NFT (AxtoAula) mengirimnya ke
   ‹dompet Burn› milik pemilik, sesuai alamat di berkas pemilik (§5) — pilihan yang masih bisa diubah, bukan 0x…dEaD yang tidak
   bisa ditarik kembali. Koin di dompet itu **belum terbakar dan tidak boleh disebut terbakar** sampai pemilik memanggil
   `burn()` dari dompet itu (AXTO memakai ERC20Burnable: suplai total benar-benar turun, lebih bersih untuk CoinGecko/CMC
   daripada mengirim ke 0x…dEaD). Pemilik bisa mengganti penerima kapan saja dengan `aturPembagian` di setiap aula.
3. **Likuiditas makin dalam** — bagian Liquidity Reserve (2 %) ditambahkan ke kolam DEX → harga lebih stabil, pembeli besar
   bisa masuk tanpa harga melonjak liar.
4. **Opsi pemilik: buyback & burn dari pendapatan USDC/ETH** — sebagian pendapatan membeli AXTO di kolam lalu membakarnya
   → tekanan beli rutin + suplai beredar turun. Belum ada di aturan pemilik; dipasang hanya bila pemilik menentukan persennya.
5. **Kepercayaan** — 50 % milik pemilik dikunci di kontrak brankas (§5), posisi likuiditas DEX dikunci (pemilik tetap
   menerima fee swap 1 %), kontrak tanpa pajak/blacklist/jeda → pemindai menilai aman → agregator dan dompet menampilkan AXTO.

## 3. Pembagian pembayaran NFT cabang

Sesuai `PERINTAH-16DES-2026.md` §5 (tafsiran kerja): dibayar AXTO → 50 % Buyback, 40 % Creator/Owner, 10 % fee platform
(5 % Treasury/Revenue, 2 % Development, 2 % Liquidity Reserve, 1 % Burn — di kontrak aula: ‹dompet Burn›, lihat §2 no. 2); dibayar USDC/ETH → 50 % Buyback, 50 % Owner
(di dalamnya fee platform 1 %). Harga tetap USDC; kurs AXTO dari kolam DEX (rata-rata waktu, tahan manipulasi sesaat), kurs
ETH dari Chainlink.

Pembaruan 17 Des — **kontrak aula situs NFT (AxtoAula, nfts.my.id dan 1th–9th.my.id)**: harga tetap dalam AXTO (100–10.000
AXTO per nomor, tanpa kurs), dibayar langsung oleh pembeli dan dibagi kontrak saat itu juga: 50 % ‹dompet BuyBack›, 40 %
‹dompet Creator›, 5 % ‹dompet Revenue›, 2 % Development → ‹dompet Treasury› (sementara, belum ada dompet Development), 2 %
‹dompet Liquidity›, 1 % ‹dompet Burn›. Admin setiap aula = ‹dompet Owner›; pembagian bisa diubah dengan `aturPembagian`.

## 4. Tambah suplai

- Kontrak AXTO sekarang (0x94b13b96688Ee1Db0ae72EEaD896235bB42246ac, terbit 25 Nov): suplai tetap 100 jt, **tidak punya
  fungsi cetak** — selamanya tidak bisa ditambah. Kode sumbernya (publik) juga masih memuat komentar presale/NOWPayments lama.
- Agar suplai bisa ditambah dari portal admin (permintaan pemilik 16 Des, dua kali) satu-satunya jalan: **kontrak AXTO baru**,
  diterbitkan **sebelum DEX dibuka** — sekarang belum ada pemegang lain, jadi ini saat termurah dan teraman. Rancangan:
  - pembagian awal langsung dari kontrak: 50 jt (50 %) brankas pemilik terkunci · 40 jt Treasury · 10 jt Liquidity →
    tidak perlu memindah koin dari dompet Revenue/Burn (hemat tiga tanda tangan dan gas dompet yang saldonya nol);
  - tambah suplai: owner mengumumkan di rantai (jumlah, tujuan), baru bisa dijalankan **7 hari** kemudian, dengan **batas
    maksimum tetap** (usulan 200 jt) — semua orang melihat lebih dulu; koin baru masuk Treasury/brankas, tercatat di portal
    admin axto.dev; owner bisa membatalkan pengumuman sebelum dijalankan;
  - tanpa pajak, blacklist, jeda; kunci perdagangan sebelum kolam DEX siap (satu arah); kode bersih tanpa presale/NOWPayments;
  - kontrak lama ditinggalkan (tidak punya kolam, tidak diperdagangkan); axto.dev hanya menampilkan alamat kontrak resmi.
  - konsekuensi jujur: setiap koin baru menambah suplai — bila permintaan tidak ikut naik, harga turun; pemindai token menandai
    „mintable“ (risiko sedang) — jeda 7 hari dan batas maksimum mengurangi kekhawatiran pembeli.
- Bila pemilik memilih kontrak lama: suplai tetap 100 jt (sinyal terkuat untuk harga); „tambah suplai“ di portal admin =
  melepas koin dari Treasury ke peredaran secara terjadwal.

## 5. Tahan 50 % di pemilik

- 50 jt AXTO di kontrak brankas tanpa owner (pola `AxtoVesting`): rilis 10 % per tahun penuh sejak perdagangan dibuka, habis
  dalam 10 tahun, tidak bisa dipercepat; penerima Treasury. Publik melihat bahwa separuh suplai terkunci — alasan terkuat
  pembeli berani masuk.

## 6. Janji lama yang tidak boleh dipasang lagi

- Staking 8 Des („500.000 AXTO 1 tahun → 1 BTC“, 1 jt → 2 BTC, 2 jt → 5 BTC): pada harga DEX $0,000001, 500.000 AXTO = $0,50 —
  siapa pun bisa menuntut 1 BTC. Tidak pernah tampil di situs (diperiksa 16 Des); tidak boleh dipasang.
- Presale, potongan buyback 50 % sebelum DEX, NOWPayments: rancangan lama 23 Nov–8 Des, digantikan perintah 16 Des.
- Situs tidak pernah menjanjikan harga naik atau keuntungan (risiko hukum: dianggap menawarkan investasi). AXTO disajikan
  sebagai token utilitas; catatan risiko kripto tetap tampil.

## 7. Urutan bila pemilik memilih kontrak baru

| # | Langkah | Penandatangan |
|---|---|---|
| 1 | Batalkan listing voucher di OpenSea | wallet penjual (OpenSea → Profil → Listings → Cancel) |
| 2 | Terbitkan AXTO baru (+ brankas 50 %) — pembagian otomatis | wallet Liquidity (punya 0,0016 ETH) |
| 3 | Kolam Uniswap v3 USDC/AXTO 1 %: 10 USDC + 10 jt AXTO, harga $0,000001 | wallet Liquidity |
| 4 | Kunci posisi likuiditas (opsional, disarankan) | wallet Liquidity |
| 5 | Buka perdagangan (satu arah) | wallet Treasury (perlu sedikit ETH Base) |

Semua langkah lewat satu halaman tanda tangan (parameter tetap, diuji dulu di salinan rantai Base). AI tidak memegang kunci.
