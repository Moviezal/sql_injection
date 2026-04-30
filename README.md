# UTS Pemrograman Web II - Analisis Keamanan Web (SQL Injection)

Repository ini berisi materi tugas UTS untuk mata kuliah **Pemrograman Web II**, yang berfokus pada penulisan artikel teknis berdasarkan eksperimen mandiri mengenai celah keamanan web.



## 📝 Profil Mahasiswa
* [cite_start]**Nama:** Muhammad Hafizh Alfauzi [cite: 1]
* **NIM:** 312410501
* **Kelas:** I241E
* **Program Studi:** Teknik Informatika
* **Instansi:** Universitas Pelita Bangsa

---

## 📖 Ringkasan Artikel
**Judul:** *Membongkar SQL Injection: Eksperimen Sederhana dan Cara Mencegahnya*

Artikel ini membahas tentang salah satu kerentanan paling kritis dalam keamanan web, yaitu **SQL Injection**. Di dalamnya, saya menjelaskan bagaimana sebuah input yang tidak difilter dapat memanipulasi query database dan bagaimana cara mengatasinya menggunakan *Prepared Statements*.

### Poin Utama:
* [cite_start]**Konsep:** Penjelasan teknik penyisipan perintah SQL berbahaya melalui input form[cite: 18].
* [cite_start]**Eksperimen:** Simulasi bypass login menggunakan input `' OR '1'='1`[cite: 19].
* [cite_start]**Analisis:** Mengapa sistem bisa bobol dan apa dampak kerusakannya (kebocoran data hingga pengambilalihan akun)[cite: 19].
* [cite_start]**Solusi:** Implementasi *Prepared Statement* menggunakan PHP PDO dan sanitasi input sebagai langkah mitigasi utama[cite: 19].

---

## 🧪 Detail Eksperimen
Eksperimen dilakukan dalam lingkungan lokal untuk mendemonstrasikan kerentanan pada kode backend yang masih menggunakan query dinamis.

**Contoh Kode Rentan:**
```php
$query = "SELECT * FROM users WHERE username = '$username' AND password = '$password'";
```

**Hasil Eksperimen:**
Dengan memasukkan `' OR '1'='1` pada kolom password, query akan selalu bernilai benar (*true*), sehingga akses diberikan tanpa password yang valid.

---

## 🔗 Publikasi & Referensi
* **Artikel Lengkap:** [Masukkan Link Medium/Blog Kamu di Sini]
* **Referensi Utama:**
    * [cite_start]OWASP Top Ten Project [cite: 29]
    * [cite_start]W3Schools SQL Injection Tutorial [cite: 29]
    * [cite_start]Dokumentasi PHP PDO [cite: 29]

---

### Cara Menggunakan Repository Ini
1.  [cite_start]Baca file `Tugas UTS.pdf` untuk melihat detail instruksi tugas asli[cite: 1].
2.  Lihat file `artikel.md` (jika kamu buat) atau langsung baca di platform publikasi melalui link di atas.
