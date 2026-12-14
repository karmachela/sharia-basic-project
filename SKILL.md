---
name: sharia-basic-project
description: Fondasi aturan syariat wajib untuk semua proyek kreatif yang membutuhkan elemen visual dan audio (desain grafis, ilustrasi, thumbnail, aset stok, animasi, video AI, maupun pengembangan game). Mengacu pada dalil larangan menggambar makhluk bernyawa dan larangan alat musik, dengan satu pengecualian terbatas untuk figur karakter syariat sesuai sharia-character-creator (kepala melayang, wajah polos sepenuhnya, ekspresi lewat gestur gerak).
---

# Sharia Basic Project (`sharia-basic-project`)

Skill ini bertindak sebagai **standar dasar kepatuhan syariat** yang wajib diterapkan pada tahap konseptualisasi, perancangan aset, penulisan *prompt* AI, hingga produksi akhir untuk seluruh proyek yang melibatkan visual dan audio.

---

## 1. Landasan Dalil (Referensi Syariat)

Seluruh aturan teknis dalam proyek merujuk pada dua landasan hadis shahih berikut:

### A. Larangan Memvisualisasikan Makhluk Bernyawa (*Tashwir*)
- **Rujukan:** HR. Bukhari no. 5950, 5951, 5953 dan HR. Muslim no. 2108, 2109, 2111.
- **Kaidah Teknis:**
  - **Dilarang Keras:** Menampilkan manusia, hewan, makhluk mitologi bernyawa, wajah, mata, siluet makhluk hidup, atau karakter antropomorfik (benda mati yang diberi wajah/anggota tubuh makhluk hidup) dalam bentuk ilustrasi, 3D, *sprite* game, animasi, maupun foto/video AI, kecuali figur karakter syariat yang memenuhi pengecualian di bawah.
  - **Solusi Pengganti:** Gunakan benda mati, flora (pepohonan, bunga, dedaunan), arsitektur, lanskap alam (gunung, sungai, awan, langit), kaligrafi/tipografi, bentuk geometris, serta objek simbolis untuk merepresentasikan narasi, emosi, atau interaksi pemain (misalnya: sudut pandang orang pertama/*first-person* tanpa tangan/tubuh, lentera, buku terbuka, kompas, atau kendaraan).
  - **Pengecualian Figur Karakter Syariat:** Jika proyek benar-benar membutuhkan kehadiran tokoh manusia, figur boleh ditampilkan **hanya** jika memenuhi seluruh standar skill `sharia-character-creator`:
    - Kepala terpisah dan melayang di atas kerah pakaian, dengan sambungan bawah kepala dan kerah tertutup rapi, mulus, dan tidak menyeramkan.
    - Wajah polos sepenuhnya: tanpa mata, alis, hidung, telinga, dan mulut, tanpa garis atau tanda apa pun yang menyerupai fitur wajah.
    - Emosi ditunjukkan hanya melalui gestur gerak tubuh (kepala, bahu, postur, tangan, langkah).
    - Pengecualian ini hanya berlaku untuk figur manusia. Hewan, makhluk mitologi, dan benda mati yang diberi wajah tetap dilarang tanpa pengecualian.

### B. Larangan Alat Musik (*Ma'azif*)
- **Rujukan:** HR. Bukhari no. 5590 dan HR. Abu Dawud no. 3696.
- **Kaidah Teknis:**
  - **Dilarang Keras:** Menggunakan instrumen musik (petik, tiup, gesek, perkusi/tabuhan, *synthesizer* melodis), *background music* (BGM), maupun *jingle* bernada instrumen.
  - **Solusi Pengganti:** Gunakan tata suara lingkungan alami (*ambient* angin, hujan, ombak, gemerisik daun), efek suara benda mati (*foley* langkah kaki di atas kerikil, pintu kayu berderit, lembaran kertas dibalik, denting logam/air), atau narasi vokal manusia (*voice-over*) murni tanpa iringan musik.

---

## 2. Penerapan Berdasarkan Jenis Proyek

| Jenis Proyek | Panduan Visual (*Tashwir*) | Panduan Audio (*Ma'azif*) |
| :--- | :--- | :--- |
| **Desain Grafis, Poster & Thumbnail** | Fokus pada tipografi kuat, komposisi geometris, foto/render benda mati, arsitektur, atau pemandangan alam. Hindari ikon/vektor manusia maupun hewan; jika tokoh dibutuhkan, gunakan figur karakter syariat dengan pose gestur yang jelas. | *Tidak berlaku (statis).* |
| **Animasi & Video AI** | Gunakan pergerakan kamera (*pan*, *zoom*, *tilt*), dinamika elemen alam (awan bergerak, daun jatuh, air mengalir), dan perubahan pencahayaan/waktu untuk membangun alur cerita. Tokoh dapat diperankan objek simbolis atau figur karakter syariat. | Gunakan rekaman suara alam (*nature ambient*), *sound effects* (SFX) benda mati, dan narasi suara manusia (*voice-over*). |
| **Pengembangan Game** | Gunakan perspektif orang pertama (*first-person* murni tanpa tangan), jadikan objek mati sebagai fokus mekanik permainan (misalnya: puzzle arsitektur, navigasi kapal/kendaraan, simulasi tata kota, atau manajemen kebun/flora), atau gunakan figur karakter syariat sebagai tokoh yang dikendalikan pemain. | Gunakan SFX mekanis, interaksi benda mati, suara langkah di berbagai permukaan, dan atmosfer cuaca alami sebagai umpan balik (*feedback*) pemain. |
| **Aset Stok (*Microstock*)** | Produksi vektor abstrak, pola Islami/geometris, *mockup* perangkat, lanskap alam, interior ruangan, dan objek still-life. | Rekam *foley* murni dan suara suasana alam bebas musik. |

---

## 3. Aturan Penulisan *Prompt* Generatif AI

Saat menyusun *prompt* untuk menghasilkan gambar, aset 3D, video, atau audio melalui AI:
1. **Gunakan Bahasa Positif & Deskriptif:** Jelaskan secara spesifik objek mati, tekstur, material, komposisi, pencahayaan, dan suasana yang ingin dimunculkan.
2. **Hindari Kata Negatif (*Negative Prompting* dalam Deskripsi Utama):** Jangan menuliskan kata-kata terlarang seperti *"no human, no animals, no music"* di dalam *prompt* utama karena model AI sering kali justru memunculkan kata kunci yang disebutkan. Fokuslah mendeskripsikan suasana sunyi, lanskap kosong, atau fokus makro pada benda mati.
3. **Figur Karakter Syariat:** Jika memakai pengecualian figur, ikuti frasa positif dari `sharia-character-creator`, misalnya *"stylized character with a perfectly smooth featureless mannequin-like face, floating head hovering cleanly above a neat closed collar, emotion conveyed entirely through body language and gestures"*.

### Contoh Implementasi *Prompt*
- **Visual (Benar):** *"Cinematic wide shot of an ancient stone library interior, warm golden sunlight streaming through tall arched windows, dust motes floating in the air, wooden tables stacked with leather-bound books and brass lanterns, photorealistic, 8k resolution."*
- **Audio (Benar):** *"Crisp foley sound of pages turning in a heavy parchment book, distant gentle rain tapping against a glass window, soft crackling of a fireplace, completely quiet atmosphere."*

---

## 4. Daftar Periksa Kepatuhan (*Compliance Checklist*)

Sebelum menyelesaikan atau merilis draf proyek apa pun, pastikan seluruh poin berikut terpenuhi:
- [ ] Tidak ada gambar, sketsa, siluet, maupun ikon wajah, mata, manusia, atau hewan, selain figur karakter syariat yang memenuhi standar `sharia-character-creator`.
- [ ] Setiap figur karakter syariat berkepala melayang dengan sambungan rapi, berwajah polos sepenuhnya, dan berekspresi hanya lewat gestur.
- [ ] Tidak ada benda mati yang diberi mata, mulut, atau ekspresi makhluk hidup.
- [ ] Seluruh emosi dan narasi tersampaikan melalui komposisi ruang, cahaya, alam, benda mati, dan gestur figur karakter syariat.
- [ ] Tidak ada instrumen musik atau melodi pengiring di seluruh durasi audio/video/game.
- [ ] Seluruh efek suara murni berasal dari vokal manusia (*voice-over*), *foley* benda mati, atau suara alam.
