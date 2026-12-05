# Peta Nasional Bandara Indonesia (Simulasi)

Peta interaktif seluruh bandara Indonesia — 439 bandara dapat diklik, dengan lapisan simulasi KKOP dan footprint kebisingan LAmax.

## Isi peta

- **439 marker bandara** — nama, kode ICAO/IATA, provinsi, panjang runway, kode referensi ICAO, jenis pesawat yang melayani, dan daftar jenis pesawat yang dapat dilayani.
- **KKOP simulasi (112 bandara)** — 7 kawasan per SNI 03-7112-2005 (permukaan utama, pendekatan, risiko kecelakaan, transisi, horizontal-dalam, kerucut, horizontal-luar) beserta batas ketinggian. Lapisan default mati.
- **Footprint kebisingan LAmax (86 bandara)** — ambang 70/85 dBA untuk fase takeoff dan approach/apron, untuk B737, ATR, dan A320 (proxy dari model B737, ditandai). Lapisan default mati.

## Data

- Daftar bandara: Direktorat Jenderal Perhubungan Udara (Hubud), 596 bandara.
- Koordinat, elevasi, arah runway, dan koordinat threshold: OurAirports (data terbuka).
- Kemampuan pesawat: uji amplop berdasarkan kode referensi ICAO + panjang runway yang dibutuhkan tiap tipe (ARFL MTOW).
- Model kebisingan: simulator turunan dari studi Bandara Mathilda Batlayeri (hanya B737, C-130H, ATR).

## Penting — simulasi, bukan dokumen resmi

- Peta ini **SIMULASI / VISUALISASI — BUKAN DOKUMEN RESMI**. Lapisan KKOP bukan peta KKOP resmi, dan footprint kebisingan bukan hasil pengukuran lapangan.
- Kontur WECPNL **tidak termasuk** — data jumlah pergerakan per tipe pesawat belum ditemukan dari sumber terbuka.
- 7 bandara dengan kecocokan nama yang meragukan tidak ditampilkan di peta; 3 bandara besar (Kualanamu, Kertajati, YIA) belum masuk lapisan KKOP/kebisingan karena arah runway-nya tidak ada di data.

Disusun oleh Winova untuk Nova Teddy C.
