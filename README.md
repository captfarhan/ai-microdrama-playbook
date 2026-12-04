![cover](assets/cover.png)

# AI Micro-Drama Playbook

Panduan praktis bikin micro-drama vertikal pakai AI video, dari ide cerita sampai klip promo, khusus buat pasar Indonesia.

## Masalah yang diselesaikan

Banyak kreator langsung generate video, terus baru sadar di tengah jalan:

- Ceritanya ga nahan orang lanjut ke episode 2, apalagi bayar koin.
- Premisnya ternyata mirip banget sama film atau novel KBM yang udah ada.
- Budget jebol karena ga ngitung retake dan ga tau harga per detik tiap model.
- Seriesnya jadi, tapi sepi karena promo cuma upload trailer sekali.

Playbook ini ngasih urutan kerja yang jelas biar lu ga ngulang kesalahan yang sama.

## Isi repo

| File | Isinya |
|---|---|
| [docs/01-framework-cerita.md](docs/01-framework-cerita.md) | Format micro-drama, hook 3 detik, cliffhanger, paywall & model koin, pola 7 lapis drama hits Indonesia, cue lokal |
| [docs/02-outline-episode.md](docs/02-outline-episode.md) | Cara nyusun outline 60-80 episode: aturan dunia, audit logika, tabel per babak, ritme |
| [docs/03-cek-orisinalitas.md](docs/03-cek-orisinalitas.md) | Cek orisinalitas level plot, bukan cuma judul |
| [docs/04-budget-produksi.md](docs/04-budget-produksi.md) | Hitungan durasi ke detik generate ke biaya, mix model murah vs premium, retake, snapshot harga AI video |
| [docs/05-distribusi.md](docs/05-distribusi.md) | Clip flood, caption gaya netizen, clip bank, dasar TikTok Drama Center |
| [docs/06-audit-klip-viral.md](docs/06-audit-klip-viral.md) | Cara milih episode/momen mana yang paling layak jadi klip promo |
| [templates/outline-episode.md](templates/outline-episode.md) | Template outline siap isi |
| [skill/SKILL.md](skill/SKILL.md) | Versi agent skill (Claude Code dan agent lain) |

## Cara pakai

**Kalau lu ga ngoding:**

1. Baca `01-framework-cerita.md` dulu. Bikin 3 opsi premis, pilih 1.
2. Cek premis lu pakai `03-cek-orisinalitas.md` sebelum jatuh cinta sama ceritanya.
3. Copy `templates/outline-episode.md`, isi pakai panduan `02-outline-episode.md`.
4. Hitung budget pakai `04-budget-produksi.md` sebelum generate satu klip pun.
5. Pas series hampir jadi, siapin clip bank pakai `05-distribusi.md` dan `06-audit-klip-viral.md`.

**Kalau lu pakai AI agent (Claude Code, dll):** copy folder `skill/` ke folder skills agent lu, terus minta "bikinin opsi cerita micro-drama" atau "hitung budget series 80 episode".

Catatan: angka harga dan data pasar di sini snapshot. Selalu cek ulang ke sumber sebelum dipakai buat keputusan duit.

---

Dibuat oleh [captFarhan](https://github.com/captfarhan) · [Substack](https://callmecaptainfarhan.substack.com) · IG [@capt.ads](https://instagram.com/capt.ads)
