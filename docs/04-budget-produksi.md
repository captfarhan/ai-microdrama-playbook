# 04. Budget & Kelayakan Produksi

Hitung ini **sebelum** janji timeline ke siapa pun.

## Rumus dasar

1. **Detik jadi** = durasi (menit) x 60.
   120 menit = 7.200 detik.
2. **Detik generate** = detik jadi x pengali retake.
   - Skenario realistis kalau shot list rapi: x1,3-1,5.
   - Skenario berat (yield editorial ~25%, sekitar 4 generate per 1 shot kepakai, data invideo untuk film pendek AI): x4.
   120 menit di skenario x4 = 28.800 detik ≈ 6.000 klip 4-8 detik.
3. **Klip per hari** = total klip / hari produksi.
   Di atas ~200 klip/hari itu udah di luar kemampuan 1 orang prompt manual. Butuh batch via API dari shot list + tim review & edit.
4. **Biaya** = detik generate x harga per detik (per model).

Selalu tulis pengali retake sebagai asumsi, jangan diselipin diam-diam.

## Contoh hitungan

**1 episode 60 detik, Seedance 2.5 via BytePlus 720p ($0,231/s):**

| Skenario | Detik generate | Biaya klip |
|---|---|---|
| Tanpa retake | 60 | ~$14 |
| Retake x1,5 | 90 | ~$21 |
| Yield 25% (x4) | 240 | ~$55 |

Belum termasuk suara, musik, edit.

**Series 120 menit pakai mix model** (80% shot model murah ~$0,03/s, 20% shot premium ~$0,20/s, yield x4):
28.800 x (0,8 x 0,03 + 0,2 x 0,20) = 28.800 x 0,064 ≈ **$1.840**.
Kisaran wajar untuk 120 menit: sekitar $1.000-1.800 buat video doang.

## Strategi mix model

- **Model murah (~80% shot):** dialog, close-up, filler. Contoh: Veo 3.1 Lite/Fast, Hailuo/MiniMax.
- **Model premium (10-20% shot):** hero shot, momen klip, adegan multi-shot. Contoh: Kling, Seedance.
- Draft di 480p, render final cuma buat shot yang udah di-approve.
- Lewat API resmi biasanya jauh lebih murah dibanding platform kredit atau studio all-in-one.
- Reseller pihak ketiga (kie.ai dan sejenisnya): tes batch kecil dulu sebelum beli kredit banyak. Cek juga kualitas suara bahasa Indonesia di model yang native audio.

## Cara bandingin harga

1. Samain semua ke $/detik di resolusi yang sama.
2. Hitung biaya per episode 60 detik (klip doang), lalu per series (episode x durasi).
3. Tulis pengali retake sebagai asumsi (x1,3-1,5).
4. Cek batasan platform (panjang series, jumlah karakter) dan kuota kredit bulanan, bukan cuma harga satuan.

## Benchmark publik

- Film pendek AI terdokumentasi: $315-750 per menit jadi, 2-5 hari, tim 1-4 orang, durasi 1-5 menit (invideo). Long-form dalam seminggu itu lompatan berkali lipat, bilang jujur.
- China: 90% rilis short-drama 2026 dibuat AI, produksi ≤5 hari, biaya sekitar 1/5 dari sebelumnya (Seoul Economic Daily).
- Bottleneck sebenernya biasanya **waktu review & edit manusia**, bukan duit.

## Snapshot harga AI video

> ⚠️ **Snapshot Nov 2026, cek ulang.** Harga berubah cepat. Angka di bawah dari halaman harga vendor/reseller publik dan artikel pembanding. Selalu sebut jalurnya (route) bareng harganya.

### Harga per detik (umum)

| Model / jalur | $/detik | Catatan |
|---|---|---|
| Veo 3.1 Lite 720p + audio (kie.ai) | ~0,019 | Paling murah buat filler dialog |
| Veo 3.1 Fast 720p + audio (kie.ai) | ~0,0375 | Harga list Google Vertex $0,10-0,15 |
| Hailuo / MiniMax H3 768p (kie.ai, promo WaveSpeed) | ~0,04 | Resmi $0,08 |
| Kling 3.0 Turbo 720p + audio (API resmi) | ~0,112 | |
| Seedance 2.5 (median 4 provider) | ~0,27 | Kualitas paling tinggi buat multi-shot |

### Seedance 2.5 per jalur

API resmi Seedance ditagih per token (durasi x lebar x tinggi x fps / 1024), jadi angka per detik beda-beda tergantung konversi dan markup reseller.

| Jalur | Harga | Catatan |
|---|---|---|
| BytePlus ModelArk (resmi) | 480p ~$0,103/s · 720p ~$0,231/s · 1080p ~$0,569/s | Generate yang keblok moderasi gratis, take yang lu ga suka tetap bayar. Maks 1080p |
| fal.ai | ~$0,47/s di 720p | |
| Dreamina | 37 kredit/s di 720p | Paket $15/1.575 kredit ≈ $0,35/s, cuma ~42 detik per bulan |
| Higgsfield | ~$0,78/s di 1080p | Klip 8 detik ≈ $6,27 |
| Oakgen (studio all-in-one) | ~$0,72/s 720p · ~$1,77/s 1080p | Jalur paling mahal |

### Studio micro-drama all-in-one (contoh: Oakgen Micro Drama)

- Jalan di MiniMax H3 768p, sekitar $0,05-0,09/s tergantung paket. Episode 60 detik ≈ $4,5-8 all-in.
- **Batas keras: maks 300 detik per series dan 4 karakter.** Cocok buat tes premis atau pilot, ga bisa buat series 60-80 episode.
- Info paketnya dari blog vendor sendiri dan saling kontradiksi. Anggap konten vendor, cross-check dulu.

Sumber buat cek ulang: uberllm.dev, aivideocosts.com, kling.ai/dev/pricing, modelpricetrack.com, adant.ai (Seedance 2.5 price guide).

## Pipeline 7 hari (kalau terpaksa ngebut)

1. Hari 1: story bible, reference sheet karakter & lokasi, shot list.
2. Hari 2-5: generate batch dari shot list. Voice (misal ElevenLabs) dan edit jalan paralel.
3. Hari 6-7: final edit, musik, generate ulang shot yang gagal.
