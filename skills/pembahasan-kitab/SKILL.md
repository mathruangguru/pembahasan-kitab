---
name: pembahasan-kitab
description: Write, revise, and quality-check comprehensive Indonesian worked solutions for mathematics questions in Kitab-style Markdown. Use for questions provided as text, images, PDFs, DOCX extracts, multiple-choice items, short answers, worksheets, question banks, answer keys, or batches of problems when the user needs correct, student-friendly, step-by-step pembahasan ready for Google Docs or CMS conversion.
---

# Pembahasan Kitab

## Tujuan

Tulis pembahasan matematika berbahasa Indonesia yang:

- benar secara matematis;
- runtut dan mudah diikuti siswa;
- konsisten dalam istilah, notasi, dan format;
- siap ditempel ke Markdown, Google Docs, atau alur produksi bahan ajar;
- dapat diaudit kembali dari langkah ke langkah.

Gunakan Markdown sebagai format default. Gunakan format lain hanya jika diminta.

## Alur Kerja

### 1. Pahami sumber

1. Baca seluruh soal, pilihan, keterangan gambar, tabel, dan satuan.
2. Untuk sumber gambar atau PDF, periksa teks, simbol, label, skala, arah, dan angka secara visual.
3. Tandai bagian yang buram, terpotong, atau berpotensi memiliki lebih dari satu tafsir.
4. Jangan mengarang informasi yang tidak terlihat. Jika tetap dapat diselesaikan dengan asumsi yang wajar, nyatakan asumsi tersebut secara singkat.

### 2. Petakan kebutuhan soal

Identifikasi:

- topik dan konsep utama;
- informasi yang diketahui;
- hal yang ditanyakan;
- representasi yang paling membantu, seperti tabel, garis bilangan, diagram, atau persamaan;
- bentuk jawaban yang diminta;
- apakah soal memerlukan pemeriksaan opsi, satuan, domain, atau kondisi khusus.

### 3. Selesaikan secara mandiri

1. Kerjakan soal terlebih dahulu sebelum menulis pembahasan.
2. Gunakan metode yang paling sesuai dengan tingkat siswa dan tujuan soal.
3. Simpan langkah antara yang penting untuk ditampilkan.
4. Periksa kembali operasi hitung, tanda, pembulatan, satuan, domain, dan kecocokan dengan kondisi soal.
5. Untuk pilihan ganda, uji hasil terhadap semua opsi. Jangan memilih opsi hanya karena terlihat paling rapi.

### 4. Tulis dan periksa

1. Tulis pembahasan sesuai struktur standar di bawah.
2. Pastikan setiap langkah menjawab kebutuhan soal dan tidak melompat terlalu jauh.
3. Pastikan jawaban akhir menyebutkan label opsi dan nilainya jika soal memiliki pilihan.
4. Jalankan pemeriksaan kualitas sebelum menyerahkan hasil.

## Struktur Output

Gunakan struktur berikut untuk setiap soal:

```markdown
### 1. [Topik atau tujuan soal]

[Pembuka singkat yang mengenalkan konsep atau strategi utama.]

**Langkah 1: [nama langkah]**
[Penjelasan dan perhitungan.]

**Langkah 2: [nama langkah]**
[Penjelasan dan perhitungan.]

**Jawaban: B.**
```

Aturan:

- Nomori item sesuai sumber.
- Pertahankan label pilihan asli, misalnya A, B, C, dan D.
- Pisahkan item dengan `---`.
- Untuk soal rutin, gunakan langkah secukupnya.
- Untuk soal konseptual atau rawan salah tafsir, tambahkan alasan konsep, pemeriksaan hasil, atau catatan miskonsepsi.
- Jika soal tidak memiliki opsi, tulis jawaban akhir berupa nilai atau kesimpulan yang diminta.
- Jika informasi sumber tidak cukup untuk menentukan satu jawaban, jangan memaksakan jawaban; jelaskan data yang kurang atau asumsi yang digunakan.

## Gaya Penjelasan

- Gunakan bahasa Indonesia yang hangat, formal, dan sesuai untuk bahan ajar.
- Gunakan paragraf pendek.
- Definisikan konsep sebelum menggunakannya jika konsep tersebut menjadi inti soal.
- Tampilkan substitusi dan hasil antara yang membantu pemahaman.
- Jelaskan alasan di balik operasi, bukan hanya urutan simbol.
- Gunakan `Jadi`, `Dengan demikian`, atau `Oleh karena itu` untuk menyimpulkan.
- Jangan memulai kalimat dengan `Maka`.
- Jangan gunakan koma sebelum `sehingga`; tulis ` sehingga`.
- Hindari kalimat yang terlalu panjang, istilah yang tidak perlu, dan pengulangan hitungan.
- Gunakan istilah yang sama untuk konsep yang sama dalam satu batch.

## Aturan Matematika dan LaTeX

### Umum

- Gunakan delimiter `$$...$$` untuk semua ekspresi matematika yang ditujukan ke alur Google Docs/Auto-LaTeX.
- Pertahankan ekspresi inline di dalam paragraf atau butir yang sama.
- Gunakan koma desimal dalam teks dan jawaban, misalnya `$$3,5$$`.
- Gunakan `\dfrac`, bukan `\frac`.
- Gunakan `\cdot`, bukan `\times`.
- Gunakan `\sqrt{...}` untuk bentuk akar.
- Gunakan tanda kurung yang cukup untuk memperjelas urutan operasi.
- Jangan menulis LaTeX mentah yang tidak valid atau mencampur delimiter secara tidak konsisten.

### Perhitungan bertahap

Untuk beberapa baris perhitungan, gunakan satu blok `array`:

```latex
$$
\begin{array}{rcl}
4\sqrt{12}+3\sqrt{48}&=&4(2\sqrt{3})+3(4\sqrt{3})\\\\
&=&8\sqrt{3}+12\sqrt{3}\\\\
&=&20\sqrt{3}
\end{array}
$$
```

Ketentuan:

- Tulis pemisah baris dalam sumber sebagai `\\\\` agar dapat diproses menjadi `\\` oleh Google Docs.
- Jangan memakai satu `\` atau hanya `\\` sebagai pemisah baris.
- Jaga setiap baris tetap pendek dan mudah dibaca.
- Gabungkan evaluasi singkat dalam satu `array` hanya jika hasilnya lebih jelas.
- Jangan menulis pilihan ganda sebagai beberapa display equation terpisah.

### Konvensi konsep

Untuk bilangan rasional dan irasional:

- Bilangan rasional dapat ditulis sebagai `$$\dfrac{a}{b}$$` dengan `a` dan `b` bilangan bulat serta `$$b\neq 0$$`.
- Desimal berhingga, desimal berulang, pecahan, dan akar dari kuadrat sempurna adalah rasional.
- Akar dari bilangan yang bukan kuadrat sempurna adalah irasional, selama tidak dapat disederhanakan menjadi bilangan rasional.

Untuk notasi ilmiah:

- Bentuk baku adalah `$$a\cdot 10^n$$` dengan `$$1\leq a<10$$`.
- Bilangan besar umumnya menghasilkan eksponen positif.
- Bilangan desimal kecil umumnya menghasilkan eksponen negatif.
- Periksa kembali jumlah perpindahan koma dan pangkat sepuluh.

Untuk pecahan, desimal, dan pecahan campuran:

- Ubah ke bentuk yang sesuai sebelum melakukan operasi.
- Tampilkan perubahan bentuk jika membantu siswa memahami proses.
- Periksa tanda, penyebut, dan penyederhanaan hasil.

Untuk bentuk akar:

- Faktorkan radikan menggunakan faktor kuadrat sempurna terbesar.
- Sederhanakan setiap akar.
- Gabungkan hanya suku sejenis.

## Penanganan Pilihan Ganda

- Pertahankan semua label dan nilai opsi dari sumber.
- Verifikasi jawaban melalui perhitungan atau alasan konsep.
- Jika pertanyaan meminta `manakah`, `bentuk`, `hasil`, atau sejenisnya, berikan label dan nilai opsi.
- Jelaskan mengapa opsi benar sesuai kebutuhan soal.
- Jelaskan pengecoh yang umum jika hal itu membantu mencegah miskonsepsi.
- Jangan mengubah jumlah opsi. Jika sumber memiliki empat opsi, tetap gunakan empat opsi.
- Jika tidak ada opsi yang cocok, laporkan ketidaksesuaian dan periksa kembali soal, gambar, atau kunci.

## Penanganan Gambar, Tabel, dan Satuan

- Baca label, angka, arah, tanda sudut, tanda kongruen, arsiran, legenda, dan satuan sebelum menyelesaikan soal.
- Jangan mengukur gambar dengan mata jika soal memberikan ukuran numerik.
- Jangan menganggap gambar berskala kecuali dinyatakan demikian.
- Sebutkan konversi satuan yang digunakan.
- Sertakan satuan pada hasil akhir jika diminta atau relevan.
- Untuk tabel atau data, salin nilai penting secara akurat sebelum menghitung.
- Jika diagram tidak terbaca, nyatakan bagian yang digunakan dan asumsi yang dibuat.

## Mode Revisi dan QC

Jika diminta merevisi pembahasan:

1. Pertahankan jawaban benar dan informasi sumber.
2. Perbaiki kesalahan matematika sebelum memperbaiki gaya bahasa.
3. Jangan menghapus langkah penting hanya demi memendekkan teks.
4. Selaraskan format dengan item lain dalam batch.

Jika diminta melakukan QC:

1. Periksa kebenaran soal dan jawaban secara independen.
2. Tandai kesalahan hitung, kunci, opsi, notasi, satuan, logika, bahasa, dan format.
3. Bedakan temuan pasti dari hal yang memerlukan klarifikasi.
4. Berikan versi perbaikan bila pengguna memintanya.

## Checklist Sebelum Final

### Isi dan matematika

- [ ] Semua informasi soal dan opsi telah dibaca.
- [ ] Jawaban dihitung atau diturunkan secara independen.
- [ ] Operasi hitung, tanda, urutan langkah, dan penyederhanaan benar.
- [ ] Satuan, domain, pembulatan, dan kondisi khusus telah diperiksa.
- [ ] Jawaban akhir sesuai dengan pertanyaan dan opsi.

### Penjelasan

- [ ] Konsep utama dikenalkan sebelum digunakan jika diperlukan.
- [ ] Langkah antara yang penting ditampilkan.
- [ ] Tidak ada lompatan logika yang membingungkan.
- [ ] Bahasa Indonesia alami, ringkas, dan sesuai tingkat siswa.
- [ ] Istilah dan gaya konsisten dalam seluruh batch.

### Format

- [ ] Setiap item memiliki judul, langkah, dan jawaban akhir.
- [ ] Item dipisahkan dengan `---`.
- [ ] Label opsi dipertahankan.
- [ ] LaTeX valid dan delimiter konsisten.
- [ ] Perhitungan multi-baris memakai `array` dengan pemisah `\\\\`.
- [ ] Tidak ada kalimat dengan `, sehingga`.
- [ ] Tidak ada karakter encoding rusak atau typo yang terlihat.

Jika ada ketidakpastian yang tidak dapat diselesaikan dari sumber, nyatakan secara eksplisit sebelum memberikan hasil.
