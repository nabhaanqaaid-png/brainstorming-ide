# Desain SciSpark v3.5

## Keputusan
- Pengguna publik; Tamu boleh memakai tanpa login.
- Login hanya Google (Better Auth, perlu diverifikasi).
- Cloudflare Workers (hosting + proxy API), D1 (akun dan Vault), R2 (guidebook milik Pengguna).
- API key Gemini milik masing-masing, disimpan di localStorage.
- Bun, Ultracite + Biome, font Satoshi, aksen biru, Bahasa Indonesia.

## Alur
Guidebook → Arah Inovasi → Radar Masalah → Brainstorm Studio → Vault Ide. Tab Pusat Data berdiri sendiri.

## Fitur tambahan versi pertama
| Fitur | Isi | Batasan |
|---|---|---|
| Kerangka naskah | Outline bab per mode LKTI/PKM/Esai, BPC, BCC | Mengikuti guidebook bila ada |
| Cek Novelty | Penelitian paling mirip dengan judul dan celah riset | Hanya berlaku untuk database yang dicek, bukan bukti kebaruan |
| Kesesuaian teori | Teori pendukung, asumsi lemah, bukti yang perlu dicari | Analisis penuh butuh key Gemini; offline hanya daftar periksa |
| Alternatif novelty | Beberapa arah pembeda dari ide yang sama | Perlu dicek ulang lewat Cek Novelty |
| Alur berpikir | Masalah → akar penyebab → celah → teori → mekanisme → solusi → dampak | Bisa diedit |
| Saran | Perbaikan per kriteria rubrik | |

## Sumber literatur (usulan, akses tiap API perlu diverifikasi)
- API: OpenAlex, Crossref, PubMed, Europe PMC, Semantic Scholar, arXiv, DOAJ, DataCite, OpenAIRE, CORE (butuh key).
- Deep-link: Google Scholar, Garuda, SINTA, Neliti.
- Hasil digabung dan diduplikasi berdasarkan DOI. Sumber yang gagal dilewati.

## Urutan pengerjaan
1. Kerangka proyek, lima tab, desain.
2. Radar, proxy literatur, fallback kurasi.
3. Guidebook dan Brainstorm Studio, ekspor Markdown.
4. Vault, login Google, D1, R2.
5. Fitur tambahan.
6. E2E dengan agent-browser, lalu deploy.
