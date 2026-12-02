# DESIGN.md — Portofolio Rafi Atha Fahero

**Status:** Terkunci 2 Desember 2026 · **Berlaku untuk:** `rafiathafahero.com`
Setiap sesi Claude Code membaca berkas ini sebelum menyentuh tampilan. Nilai di bawah ini ditulis sekali sebagai variabel CSS dan halaman hanya memakai **nama** variabelnya, tidak pernah nilai mentahnya.

**Acuan visual:** Mockup Opsi D v2 dan Prototipe Gerakan Portofolio.

---

## 1. Arah

**Ide:** konsol operasi. Setiap lab dilaporkan seperti status layanan, dibangun, dirusak, lalu dipulihkan.
**Rasa:** gelap, tenang, percaya diri, teknis tanpa jadi klise hacker.
**Asal-usul:** struktur tata letak, navigasi, dan ritme bagian bernomor terinspirasi dari leandropuca.it. Aksen warna, gambar pembuka, isi, dan semua teks adalah milik Rafi. Logo, foto, ilustrasi, dan copy situs itu tidak dipakai.

---

## 2. Warna

Satu tema saja, gelap. Tidak ada mode terang.

| Variabel | Nilai | Peran |
|---|---|---|
| `--bg` | `#09090A` | Latar halaman |
| `--panel` | `#141416` | Kartu proyek, blok terminal, isian form |
| `--line` | `#1F1F22` | Garis pemisah bagian dan baris, latar tag |
| `--dim` | `#3A3A3F` | Border tombol sekunder, garis atas statistik, garis luar angka besar |
| `--muted` | `#5E5E64` | Kata yang belum menyala di efek per kata, angka penghitung tidak aktif. **Hanya untuk teks 24px ke atas** |
| `--smoke` | `#8B8B90` | Label, tanggal, teks sekunder |
| `--soft` | `#C9C7C1` | Isi paragraf |
| `--bone` | `#ECEAE4` | Teks utama dan judul |
| `--amber` | `#E0A33E` | **Satu-satunya aksen:** tombol utama, angka statistik, status `[OK]`, penanda bagian, garis bawah tautan saat disorot, fokus |
| `--error` | `#F2555A` | Pesan galat form kontak |
| `--success` | `#5FB98A` | Konfirmasi form kontak terkirim |

**Kenapa amber:** warna lampu status di ruang operasi dan data center, sehingga berakar pada bidang Rafi. Hijau terminal sengaja dihindari karena klise hacker.

**Aturan:**
- Amber dipakai hemat, hanya untuk hal yang harus diperhatikan. Tidak pernah dipakai sebagai latar bagian
- Warna tidak pernah menjadi satu-satunya pembawa makna. Galat form selalu disertai teks
- Kontras: `--bone`, `--soft`, dan `--smoke` di atas `--bg` lolos 4.5:1. `--bg` di atas `--amber` juga lolos. `--muted` hanya untuk teks besar

---

## 3. Tipografi

| Peran | Huruf | Berat |
|---|---|---|
| Display | **Big Shoulders Display**, cadangan `Impact, "Arial Narrow", sans-serif` | 800, 900 |
| Teks | **Familjen Grotesk**, cadangan `system-ui, sans-serif` | 400, 500, 600 |
| Data terminal | **JetBrains Mono**, cadangan `ui-monospace, monospace` | 400, 500 |

### Skala

| Nama | Ukuran | Tinggi baris | Gaya | Dipakai di |
|---|---|---|---|---|
| `display-xl` | `clamp(64px, 10vw, 148px)` | 0.86 | Display 900, huruf kapital | Judul pembuka, judul Kontak (sampai 168px) |
| `display-l` | `clamp(48px, 8vw, 120px)` | 0.86 | Display 900, huruf kapital | Judul bagian |
| `display-m` | `clamp(44px, 6.4vw, 92px)` | 0.86 | Display 900, huruf kapital | Judul bagian Proyek yang ditahan |
| `statement` | `clamp(26px, 3.4vw, 44px)` | 1.2 | Teks 500 | Paragraf Tentang, kutipan carousel (sampai 50px) |
| `card-title` | `clamp(30px, 2.8vw, 38px)` | 1.0 | Display 800, huruf kapital | Judul kartu proyek |
| `lead` | 18–20px | 1.55 | Teks 400 | Paragraf pembuka, kontak |
| `body` | 17px (16px di kartu) | 1.6 | Teks 400 | Isi umum |
| `small` | 14–15px | 1.5 | Teks 400 | Label, tanggal, penanda bagian |
| `mono` | 14px (12px di HP), token hasil 20px | 1.9 | Mono 400–500 | Terminal, `[UU]`, `82%`, `4/4` |

**Aturan:**
- Tidak ada teks di bawah 13px. Tag memakai ukuran minimum itu
- Isi paragraf maksimal sekitar 32em per baris
- **Huruf kapital display hanya untuk frasa pendek.** Bahasa Indonesia lebih panjang dari bahasa Inggris, jadi satu baris judul maksimal sekitar empat kata. Kalau lebih, pecah baris dengan sengaja atau pendekkan kalimatnya
- Label ditulis dengan huruf kalimat biasa, tidak huruf kapital semua dan tidak berjarak lebar
- Mono **hanya** untuk token yang memang berasal dari terminal, tidak untuk hiasan

---

## 4. Spasi dan tata letak

- **Skala dasar 4px:** 4, 8, 12, 16, 20, 24, 28, 32, 40, 48, 56, 72, 88, 96, 128
- **Tepi kiri-kanan:** `--pad: clamp(16px, 3.334vw, 48px)`
- **Lebar isi maksimal:** 1280px
- **Jarak atas-bawah bagian:** `clamp(72px, 9vw, 128px)`
- **Satu kolom.** Pengecualian: pembuka (judul kiri, terminal kanan), kartu proyek yang berjajar, grid statistik, dan grid kemampuan
- **Titik pecah:** di bawah 900px semuanya tersusun ke bawah dan geser horizontal mati. Di bawah 600px baris Pelatihan menjadi satu kolom dan penanda gulir disembunyikan
- `html { scroll-padding-top: 84px }` supaya tautan jangkar tidak tertutup navigasi

---

## 5. Bentuk dan kedalaman

- **Radius 0** di semua elemen. Pengecualian: tag berbentuk pil (`99px`) dan titik kursor (`50%`)
- **Tanpa bayangan.** Kedalaman hanya dari perbedaan `--panel` dan `--bg` serta garis 1px

---

## 6. Komponen

**Tombol utama.** Latar `--amber`, teks `--bg` 600, tinggi minimal 52px, padding `0 26px`. Saat disorot latarnya menjadi `--bone`. Fokus memakai garis `2px --amber` dengan jarak 4px. Saat nonaktif: opacity 0.4, tanpa efek sorot, `cursor: not-allowed`.

**Tombol sekunder.** Transparan, border `1px --dim`, teks `--bone` 500. Saat disorot bordernya menjadi `--bone`.

**Tautan navigasi.** Teks `--bone`. Saat disorot muncul garis bawah amber setebal 1px yang meluncur dari kiri dalam 0.5 detik.

**Penanda bagian.** Kotak amber 10px, lalu nomor (display 800, 26px, `--bone`), lalu label (`small`, `--smoke`). Bagian tanpa nomor hanya memakai kotak dan label.

**Kartu proyek.** Latar `--panel`, border `1px --line`, padding 26px, lebar `clamp(300px, 34vw, 440px)`. Isinya berurutan: baris atas (bidang di kiri, penghitung `01 / 04` di kanan), angka besar bergaris luar (`-webkit-text-stroke: 1px --dim`, berubah amber saat disorot), judul, satu kalimat, lalu baris bawah berisi tag pil dan token hasil mono. Seluruh kartu adalah satu tautan ke repo.

**Statistik.** Garis atas `1px --dim`, angka display 900 berwarna amber, label `--smoke`. Hanya berisi angka yang bisa diverifikasi dari repo.

**Blok terminal.** Latar `--panel`, bilah judul berisi path, isi mono dengan spasi dipertahankan, dan status `[OK]` berwarna amber. Bisa digulir ke samping di layar sempit.

**Carousel catatan.** Memakai scroller bawaan browser (`overflow-x: auto` dan `scroll-snap-type: x mandatory`), satu slide per catatan. Tombol Sebelumnya, Jeda/Putar (`aria-pressed`), dan Berikutnya berukuran minimal 48px. Bisa dikendalikan dengan tombol panah. Diberi label jelas sebagai catatan Rafi sendiri. **Tidak pernah dipakai untuk testimoni karangan.**

**Isian form (form kontak, belum dibangun).** Label di atas isian dengan huruf kalimat. Latar `--panel`, border `1px --dim`, teks 16px, tinggi minimal 52px. Saat fokus bordernya amber. Galat memakai border `--error` ditambah teks pesan di bawahnya, tidak hanya warna.

**Navigasi.** Tetap di atas, latar `rgba(9,9,10,.88)`, garis bawah `1px --line`. Nama di kiri (display 800, 22px, huruf kapital). Di kanan: tautan bagian dan pemilih `ID / EN`, tanpa ikon bendera.

**Footer.** Garis atas `1px --line`, tautan `--smoke`, dan tautan "Kembali ke atas".

---

## 7. Gambar dan ikon

- **Tanpa foto diri** (keputusan Rafi). Gambar pembuka adalah blok terminal di atas medan partikel
- **Tanpa set ikon.** Pakai label teks. Panah carousel memakai karakter `‹` dan `›`
- **Tanpa emoji**
- Tangkapan layar lab tetap di repo GitHub masing-masing, tidak di situs

---

## 8. Gerakan

**Library:** GSAP 3.12.5, ScrollTrigger, dan Lenis 1.1.13. Dipasang lewat npm lalu dibundel Astro, sehingga **di-host sendiri** dan tidak ada skrip dari server pihak ketiga. Ini menjaga CSP tetap ketat.

**Satu kurva gerak untuk semuanya:** `--ease: cubic-bezier(.16, 1, .3, 1)`. Di GSAP padanannya `expo.out`.

| Gerakan | Pemicu | Detail |
|---|---|---|
| Guliran halus | Selalu aktif, hanya di perangkat dengan mouse | Lenis `lerp: 0.1`, disinkronkan ke ScrollTrigger |
| Medan partikel | Saat pembuka terlihat | Kanvas, kepadatan sekitar 1 titik per 13.000px², 62% amber dan sisanya putih-tulang. Titik menyingkir dalam radius 110px dari kursor. **Berhenti saat pembuka tidak terlihat** |
| Terminal mengetik | Sekali, saat halaman dibuka | Perintah diketik 55ms per huruf setelah jeda 0.7 detik, lalu baris hasil muncul bergantian setiap 170ms |
| Penanda gulir | Berulang | Garis amber menetes, siklus 2 detik |
| Pembuka memudar | Seiring guliran | Naik 90px dan memudar sampai 30% saat pembuka meninggalkan layar |
| Pita alat | Berulang | Bergeser terus dengan siklus 45 detik, berhenti saat disorot |
| Muncul saat masuk layar | Elemen mencapai 92% tinggi layar | Naik 28px sambil menyala, 1 detik, jeda 0.08 detik antar elemen |
| Teks menyala per kata | Seiring guliran, dari 80% sampai 40% | Kata berubah dari `--muted` ke `--bone` |
| Angka menghitung | Sekali, saat masuk layar | Dari 0 ke nilai akhir dalam 1.6 detik |
| Geser horizontal | Bagian Proyek, layar 900px ke atas | Bagian ditahan, jarak geser sama dengan selisih lebar jalur dan lebar wadah, `scrub: 1`, penghitung ikut berubah |
| Carousel catatan | Setiap 5.2 detik | Berhenti saat disorot, saat difokus, saat tab tersembunyi, atau saat dijeda |
| Titik kursor | Perangkat dengan mouse | Titik amber 10px mengikuti kursor dalam 0.35 detik, membesar menjadi 40px dengan opacity 0.35 di atas tautan dan tombol |
| Garis bawah navigasi | Saat disorot | Meluncur dari kiri, 0.5 detik |

**Aturan wajib:**
- **`prefers-reduced-motion: reduce` mematikan semuanya.** Tidak ada animasi, transisi, guliran halus, atau autoplay, dan semua isi langsung tampil
- **Di HP (di bawah 900px):** geser horizontal mati dan kartu tersusun ke bawah. Titik kursor dan guliran halus juga mati di perangkat sentuh
- **Peningkatan bertahap:** kelas `.js` baru ditambahkan setelah GSAP berhasil dimuat. Kalau skrip gagal, semua isi tetap terlihat. Animasi hanya menambah, tidak pernah menyembunyikan isi
- **Jangan menganimasikan elemen yang memakai `filter` atau `mix-blend-mode`**, karena berat di HP
- **Tautan jangkar** diarahkan lewat `lenis.scrollTo()` dengan offset tinggi navigasi. Bagian Proyek tetap bisa dijangkau karena `id` ditaruh di pembungkus luar, tidak di jalur yang digeser
- Setelah huruf selesai dimuat, `ScrollTrigger.refresh()` dipanggil supaya ukuran tetap akurat

---

## 9. Aksesibilitas

- Tautan "Langsung ke isi" sebagai elemen pertama yang bisa difokus
- Semua kontrol bisa difokus dan menampilkan fokus yang jelas: `2px --amber` dengan jarak 4px
- Area sentuh minimal 44px, dan 48px untuk tombol carousel
- Kanvas, salinan kedua isi pita, dan titik kursor diberi `aria-hidden="true"`
- Carousel memakai `tabindex="0"`, `aria-label`, dan tombol Jeda dengan `aria-pressed`

---

## 10. Penerapan di kode

```
src/styles/tokens.css   → semua variabel di bagian 2, 3, 4, dan --ease
src/styles/global.css   → reset, html, body, aturan reduced-motion
src/scripts/motion.ts   → seluruh gerakan di bagian 8, satu tempat
```

Tailwind membaca token dari `tokens.css` lewat `@theme`, sehingga kelas seperti `bg-panel` dan `text-amber` memakai nama yang sama. **Halaman tidak pernah menulis nilai warna atau ukuran secara langsung.**
