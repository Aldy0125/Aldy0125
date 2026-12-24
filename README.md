
<p align="center">
  <img
    src="assets/profile-cover.webp"
    width="100%"
    alt="Aldy Putra Manurung - Sampul profil"
  />
</p>

<h1 align="center">Aldy Putra Manurung</h1>

<h3 align="center">
  Teknik Elektro | Jaringan Komputer | Pengembangan Layanan AI | IoT
</h3>

<p align="center">
  Institut Teknologi Del · Indonesia
</p>

<p align="center">
  <a href="https://github.com/Aldy0125">GitHub</a>
  ·
  <a href="https://aldy0125.github.io/personal-portfolio-website/">Portofolio</a>
  ·
  <a href="https://www.linkedin.com/in/aldy-putra-manurung-1baa65367/">LinkedIn</a>
  ·
  <a href="https://medium.com/@AldyPutraManurung">Medium</a>
  ·
  <a href="mailto:alldymanurung25@gmail.com">Surel</a>
</p>

---

## Tentang saya

Saya Aldy Putra Manurung, mahasiswa S1 Teknik Elektro di Institut Teknologi Del, Sumatera Utara. Saya mengambil peminatan Jaringan Komputer. Saya tertarik mempelajari bagaimana data dari sensor sampai ke aplikasi dan bagaimana jaringan tetap berfungsi ketika salah satu jalurnya terputus.

Saat magang di FlyRank AI di bidang **pengembangan layanan aplikasi berbasis AI**, saya belajar membuat API, menghubungkannya dengan basis data, dan memeriksa hasil yang diberikan model AI.

## Keahlian teknis

### Jaringan komputer dan infrastruktur

Saya mempelajari cara router memilih jalur dan cara switch meneruskan data melalui praktikum Cisco Packet Tracer dan MikroTik. Untuk otomasi jaringan, saya menggunakan Ansible, FRRouting, dan Containerlab.

### Sistem tertanam dan elektronika

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=eclipsemosquitto&logoColor=white)

Saya menggunakan Arduino Uno dan ESP32 untuk membaca sensor, mengendalikan aktuator, dan membuat prototipe rangkaian elektronik, termasuk pembaca kartu RFID.

### Bahasa pemrograman

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

### Pengembangan layanan dan AI

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

### Perangkat pengembangan dan infrastruktur

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Wokwi](https://img.shields.io/badge/Wokwi-30363D?style=flat-square)

---

## Proyek pilihan

### Jaringan dan infrastruktur

#### NetConfig Auditor

Proyek kelompok yang sedang kami kembangkan untuk mengaudit konfigurasi jaringan. Kami membandingkan konfigurasi aktual dengan rancangan, mendeteksi perubahan, memeriksa keutuhan cadangan, dan menyusun laporan pengujian dengan pendekatan Infrastructure as Code (IaC).

**Teknologi** — Python, Ansible, FRRouting, Containerlab, FastAPI, React.

[Lihat repositori](https://github.com/Aldy0125/netconfig-auditor)

### Sistem tertanam dan IoT

#### Pemantauan dan kendali perangkat IoT dengan ESP32

ESP32 mengirim suhu dan kelembapan dari DHT22 melalui MQTT. Melalui jalur pesan yang sama, pengguna dapat mengendalikan LED, motor servo, dan NeoPixel dari jarak jauh.

**Teknologi** — ESP32, C++, DHT22, MQTT, FastLED, ESP32Servo.

[Lihat repositori](https://github.com/Aldy0125/IoT_Smart_Environment_Monitoring_-_Control_System)

#### Kunci pintu dengan kata sandi pada ESP32

Pengguna memasukkan kata sandi lewat papan tombol 4×4. LCD menunjukkan status kunci dan servo menyimulasikan gerakan membuka atau mengunci pintu.

**Teknologi** — ESP32, C++, Keypad, LCD I2C, Servo.

[Lihat repositori](https://github.com/Aldy0125/esp32-door-lock-system)

#### Simulasi kunci pintu dengan kartu RFID

Arduino membaca identitas kartu melalui MFRC522 menggunakan SPI. Jika identitas cocok, motor servo bergerak dan LED menyala.

**Teknologi** — Arduino Uno, C++, MFRC522, SPI, Servo.

[Lihat repositori](https://github.com/Aldy0125/RFID-SmartLock-System)

### Pengembangan layanan dan AI

#### Pencatatan pemakaian dan tagihan layanan model bahasa

Layanan ini mencatat pemakaian setiap pelanggan dalam transaksi basis data, membatasi kuota, dan menangani pembayaran uji melalui Stripe. Inngest memproses laporan di latar belakang. Pengujian menggunakan Pytest.

**Teknologi** — Python, FastAPI, PostgreSQL, SQLAlchemy, Stripe, Inngest, Pytest.

[Lihat repositori](https://github.com/Aldy0125/flyrank-capstone-metering-billing)

#### Alur keputusan berbasis AI

Pengguna menyusun alur keputusan secara visual. Jawaban AI menentukan cabang `YES` atau `NO` yang diikuti. Riwayat dan alasan keputusan bisa diperiksa setelah alur berjalan.

**Teknologi** — Next.js, React, TypeScript, React Flow, Inngest, Groq, SQLite.

[Lihat repositori](https://github.com/Aldy0125/flyrank-mini-backend)

#### Autentikasi pengguna dengan FastAPI dan Supabase

Layanan untuk pendaftaran, proses masuk, penerbitan token JWT, dan pembatasan akses ke rute API.

**Teknologi** — Python, FastAPI, Supabase Auth, JWT.

[Lihat repositori](https://github.com/Aldy0125/fastapi-supabase-auth)

#### API pengelolaan tugas dan klasifikasi pesan dengan AI

API ini mengelola tugas serta mengelompokkan pesan bantuan dengan AI. Aplikasi memeriksa struktur jawaban model sebelum mengembalikannya kepada pengguna.

**Teknologi** — Python, FastAPI, SQLite, Pydantic, OpenRouter.

[Lihat repositori](https://github.com/Aldy0125/flyrank-a2-sqlite)


---

## Pengalaman

### FlyRank AI

Selama magang di bidang pengembangan layanan AI, saya mengerjakan autentikasi pengguna, integrasi basis data, pencatatan pemakaian dan tagihan, serta pemrosesan tugas di latar belakang.

### Himpunan Mahasiswa Teknik Elektro IT Del

Sebagai anggota Divisi Komunikasi dan Informasi, saya bekerja bersama tim untuk menyiapkan materi publikasi, mengelola konten digital, dan mendokumentasikan kegiatan mahasiswa.

## Lokakarya dan pameran

- **Del Tech Olympiad, Institut Teknologi Del.** Sebagai asisten lokakarya robotika, saya membantu menyiapkan stan, mengoperasikan robot berbasis AI, serta menjelaskan cara kerja dan kegunaannya kepada pengunjung.
- **Del Tech Olympiad, HME IT Del.** Saya mendemonstrasikan robot kolaboratif pada pameran yang diselenggarakan bersama UBTECH dan VOLTX.
- **Del Tech, Institut Teknologi Del.** Saya mempresentasikan proyek akhir IoT dan mendemonstrasikan pencetakan 3D kepada siswa, guru, dan pengunjung umum.

## Tulisan

- [Aldy Putra Manurung di Medium](https://medium.com/@AldyPutraManurung) — catatan belajar teknik elektro, jaringan komputer, pengembangan aplikasi AI, IoT, dan pengalaman karier.

## Bidang yang saya minati

- Jaringan komputer, otomasi jaringan, dan pengelolaan infrastruktur melalui kode
- Sistem tertanam, IoT, robotika, dan otomasi
- Perancangan rangkaian, integrasi sensor, dan pengumpulan data
- Pengembangan layanan sisi server dan aplikasi berbasis AI

## Statistik GitHub

<p align="center">
  <img
    height="170"
    src="https://github-readme-stats.vercel.app/api?username=Aldy0125&show_icons=true&theme=github_dark&hide_border=true&rank_icon=github"
    alt="Statistik GitHub Aldy"
  />
  <img
    height="170"
    src="https://github-readme-stats.vercel.app/api/top-langs/?username=Aldy0125&layout=compact&theme=github_dark&hide_border=true"
    alt="Bahasa yang paling sering digunakan"
  />
</p>

---

## Aktivitas kontribusi

<p align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="https://raw.githubusercontent.com/Aldy0125/Aldy0125/output/github-contribution-grid-snake-dark.svg"
    />
    <source
      media="(prefers-color-scheme: light)"
      srcset="https://raw.githubusercontent.com/Aldy0125/Aldy0125/output/github-contribution-grid-snake.svg"
    />
    <img
      alt="Animasi kontribusi GitHub"
      src="https://raw.githubusercontent.com/Aldy0125/Aldy0125/output/github-contribution-grid-snake.svg"
      width="100%"
    />
  </picture>
</p>

---

## Kontak

- **Portofolio:** [Aldy Putra Manurung](https://aldy0125.github.io/personal-portfolio-website/)
- **LinkedIn:** [Aldy Putra Manurung](https://www.linkedin.com/in/aldy-putra-manurung-1baa65367/)
- **Surel:** [alldymanurung25@gmail.com](mailto:alldymanurung25@gmail.com)
- **GitHub:** [Aldy0125](https://github.com/Aldy0125)
- **Medium:** [Aldy Putra Manurung](https://medium.com/@AldyPutraManurung)

---

<p align="center">
  <sub>Saya belajar dengan merakit, menguji, dan mencari tahu mengapa sesuatu bekerja.</sub>
</p>
