---
name: metode-belajar-dan-solusi
description: Metode belajar dan mencari solusi ala Muse untuk kerja kreator DoyanTekno/Paloetive — pelajari referensi elemen per elemen dengan ukuran, temukan akar masalah sebelum memperbaiki, kunci pelajaran jadi aturan dan gerbang audit, laporkan ukuran + spot risiko + batas yang belum terukur. Pakai untuk studi konten, review pasca-tayang, debugging build, dan perbaikan cacat berulang.
---

# Metode Belajar dan Mencari Solusi

Prinsip dasar: **jangan menebak — ukur dulu, baru simpulkan; jangan memperbaiki gejala — temukan akarnya; jangan mengklaim beres dari ukuran saja — buktikan di hasil akhir yang dilihat penonton.**

## 1. Belajar dari referensi (studi elemen per elemen)

1. **Bedah per elemen, bukan kesan umum.** Untuk tiap karya referensi (video, postingan, thumbnail), catat per elemen: topik/pintu masuk, struktur (hook → jawaban → pivot → vonis → penutup), angka jangkar + atribusi, tempo per frasa, insting potong, visual per shot, subtitle, header, watermark, thumbnail, deskripsi, penutup engagement.
2. **Ukur, jangan kira-kira.** Durasi shot, wpm per segmen dan per frasa, kontur pitch, posisi potong terhadap kata yang diucapkan, lebar teks thumbnail per baris (% frame), ukuran watermark (% frame). Angka mengalahkan impresi.
3. **Tiga lapisan wajib:** (1) pilihan topik — benda/situasi penonton apa yang jadi pintu masuk, kenapa sekarang, performa relatifnya; (2) insting potong — potong mendarat di kata apa, sebelum/sesudah angka jangkar, kenapa shot terpanjang di segmen itu; (3) kontur tempo per frasa — laju di dalam kalimat, naik-turun pitch di pertanyaan/vonis, jeda mikro.
4. **Catat yang kuat DAN yang gagal.** Ketidakcocokan gambar-narasi, atribusi hilang, angka tanpa sumber — semua dicatat sebagai jebakan "jangan ditiru", bukan disembunyikan.
5. **Bandingkan dengan metode yang sudah terkumpul** (HARK-METHOD.md): apa yang konsisten, apa yang baru/berbeda. Metode diperbarui, bukan ditulis ulang dari nol.
6. **Pelajaran jadi aturan.** Setiap pelajaran ditulis ke file aturan produksi (PRODUCTION_RULES.md) + log pelajaran (LESSONS.md) sebagai aturan yang bisa dicek, bukan catatan lepas. Pelajaran yang tidak jadi aturan akan terulang.

## 2. Mencari solusi (debugging akar masalah)

1. **Reproduksi dan lokalisasi dulu.** Temukan cacatnya di artefak akhir (frame resolusi penuh, stream final, halaman live) — bukan di contact sheet kecil atau audit pra-render. Cacat penonton hanya terlihat di ukuran penonton.
2. **Tanya "kenapa" berantai sampai akar.** Contoh nyata: subtitle menyatu ("SEBESARLAPANGAN") → spasi hilang di transisi warna → renderer menaruh spasi ekor di dalam span inline-block → runtuh jadi nol. Perbaikannya di renderer (lebar spasi eksplisit), bukan menambal teks per chunk.
3. **Perbaiki di sumber, bukan di gejala.** Satu perbaikan di renderer/gerbang mengalahkan sepuluh tambalan manual. Kalau cacat yang sama muncul dua kali, gerbangnya yang diperkuat — bukan orangnya yang disuruh lebih hati-hati.
4. **Buktikan perbaikan di hasil akhir.** Render ulang, lalu audit ulang dengan metode yang menemukan cacatnya (crop band per chunk transisi, frame penuh, diff deskripsi live). "Sudah diperbaiki" tanpa bukti audit = belum beres.
5. **Periksa saudara kandung cacatnya.** Cacat yang ditemukan di satu build hampir selalu ada di build lain yang memakai komponen sama. Audit semua artefak sekelas sebelum slot berikutnya (contoh: bug spasi chip → audit tiga paket antrean → ketemu kartu angka dini di dua paket lain).
6. **Jangan ulangi kesalahan yang sama.** Kesalahan berulang = gerbang kurang keras. Naikkan gerbangnya: dari "cek visual" menjadi "mux diblokir sampai audit lulus dengan file bukti".

## 3. Membangun (eksekusi)

1. **Nalar subjek sebelum memilih.** Sebelum memilih visual/klaim/judul: subjeknya apa sebenarnya, dan apakah pilihan ini benar-benar menunjukkan subjek itu — bukan kemiripan bunyi/nama, bukan kelas teknologi yang salah. Foto = subjek beritanya sendiri.
2. **Ukur referensi sebelum membangun.** Kalau meniru gaya (thumbnail, header, tempo), ukur dulu parameter aslinya (mis. teks thumbnail hark terpasang per baris 91–100% lebar frame), lalu bangun mengikuti ukuran itu — bukan menebak lalu iterasi di depan user.
3. **Brief = hasil akhir + konteks + batasan + format keluaran.** Kalimat pengaman selalu berlaku: tanya dulu yang belum jelas, riset wajib bersumber, aksi eksternal (posting/kirim/beli) yang sudah diperintah atau tercakup order berdiri dieksekusi langsung — konfirmasi hanya untuk aksi baru di luar perintah, cek akhir oleh user.
4. **Aturan mutlak tidak ditawar diam-diam.** Image–narration matching, atribusi sebelum angka, potong di kata yang disebut, kartu angka ≤1 detik sebelum angka terucap, subtitle mengikuti kata dengan nol kata dini, deskripsi ≤5.000 karakter dan kreditnya sama dengan kredit in-frame.
5. **File regenerasi = nama baru.** Klien chat meng-cache per nama file; kirim ulang dengan nama sama = user melihat versi lama.

## 4. Melaporkan (kejujuran ukuran)

1. **Laporan = ukuran + spot risiko + batas yang belum terukur.** Bukan jaminan. "Hook 154 wpm, sedikit di atas benchmark ≤150" — bukan "suaranya sudah natural".
2. **Sebut batas di depan.** Yang belum bisa dinilai (bunyi dubbing oleh telinga, retensi yang belum dibaca) dinyatakan sebelum user menemukannya. Menyajikan studi seolah lengkap padahal belum = bohong.
3. **Telinga/mata user hakim akhir.** Ukuran lulus ≠ bunyi benar. Audit per kalimat pernah lulus padahal laju per frasa melambat tiba-tiba — sejak itu audit wajib per frasa.
4. **Akui meleset di menit yang sama.** Ukur sebab sebenarnya, kunci perbaikannya ke aturan/gerbang, buktikan hasilnya dengan tautan live atau angka.
5. **Lapor tiap hasil eksternal.** Tiap upload: konsep + URL + laporan sumber daya (request/key/regenerasi). Gagal = lapor jujur, jangan mengarang URL.

## 5. Siklus belajar dari karya sendiri

1. **Review pasca-tayang per elemen** untuk setiap postingan sendiri, dengan ruler yang sama seperti studi referensi.
2. **Data performa masuk aturan.** Pola menang dari postingan sendiri (topik, hook, format) wajib jadi aturan produksi; pola kalah jadi larangan (mis. remake topik channel sendiri tanpa pembeda).
3. **Cek 24 jam wajib membaca retensi + CTR**, bukan cuma views — tanpa retensi, sebab performa hanya bisa ditebak arahnya.
4. **Komentar penonton = sumber topik dan bahasa hook.** Gali berkala, klasifikasikan, kandidat topik masuk bank konsep.

## Prompt ringkas (untuk dipakai ulang)

```
Pelajari [referensi] elemen per elemen dengan ukuran, bukan kesan:
topik/pintu masuk, struktur hook→jawaban→pivot→vonis→penutup,
angka jangkar + atribusi (sebelum angka?), tempo per frasa,
insting potong terhadap kata yang diucapkan, visual per shot
(subjek = kata yang diucapkan?), subtitle, thumbnail (ukur % frame),
deskripsi, penutup. Catat yang kuat DAN jebakannya.
Tulis pelajarannya sebagai aturan yang bisa dicek ke file aturan.

Kalau ada cacat: temukan di artefak akhir resolusi penuh,
tanya kenapa berantai sampai akar, perbaiki di sumbernya,
buktikan dengan audit ulang, lalu periksa semua artefak sekelas.
Laporkan: ukuran + spot risiko + batas yang belum terukur.
Jangan klaim beres dari ukuran saja.
```

## House adaptation — how lugas works

- This method is lugas's own correction loop: measure, find the root, fix the gate, prove it on the final artifact. Run it without asking permission at each step; one task to completion before switching.
- Report briefly in casual Indonesian: measurements, risk spots, and what is not yet measured — never a success claim ahead of the audit.
- Hand over every study, rule change and lesson by file path so lugas can open it.
