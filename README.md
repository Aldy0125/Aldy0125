# Aldy Putra Manurung

**Jaringan komputer · Backend Python · IoT**

Saya mahasiswa S1 Teknik Elektro di Institut Teknologi Del dengan peminatan Jaringan Komputer. Saya tertarik pada cara mendeteksi kesalahan konfigurasi router dan menjaga agar data dari perangkat sampai ke aplikasi. Saat magang sebagai **Backend AI Engineering Intern di FlyRank AI**, saya mengembangkan API dan mengintegrasikannya dengan basis data.

[Portofolio](https://aldy0125.github.io/personal-portfolio-website/) · [CV (PDF)](https://aldy0125.github.io/personal-portfolio-website/Aldy-Putra-Manurung-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/aldy-putra-manurung-1baa65367/) · [Medium](https://medium.com/@AldyPutraManurung) · [Surel](mailto:alldymanurung25@gmail.com)

## Proyek pilihan

### [NetConfig Auditor](https://github.com/Aldy0125/netconfig-auditor)

Dalam proyek tim ini, kami membandingkan konfigurasi aktual tiga router FRRouting dengan rancangan jaringan. Saya mengerjakan tampilan dasbor audit agar hasil eksperimen dan perbandingan konfigurasi mudah dibaca di desktop dan ponsel.

[Perubahan dasbor yang sudah digabung](https://github.com/Aldy0125/netconfig-auditor/pull/3) · [Hasil eksperimen jaringan](https://github.com/Aldy0125/netconfig-auditor#network-performance-experiments)

### [Otomasi dan validasi jaringan](https://github.com/Aldy0125/enterprise-network-automation-monitoring)

Saya membuat pemeriksa topologi dengan Python untuk menemukan kesalahan alamat IP dan konfigurasi OSPF sebelum lab Containerlab dijalankan. Pengujian saat ini memakai simulasi. Saya masih perlu menguji konektivitas langsung antara kedua router.

[Kode validasi topologi](https://github.com/Aldy0125/enterprise-network-automation-monitoring/blob/main/scripts/validate_topology.py) · [Cara mendeteksi perubahan konfigurasi](https://github.com/Aldy0125/enterprise-network-automation-monitoring/blob/main/netauto/automation/backup-and-drift.md)

### [Pencatatan pemakaian dan tagihan API](https://github.com/Aldy0125/flyrank-capstone-metering-billing)

Dalam proyek akhir FlyRank AI, saya menggunakan FastAPI dan PostgreSQL untuk mencatat pemakaian token per pelanggan. Layanan mencegah pencatatan ganda saat permintaan diulang dan menangani pembayaran dalam mode uji Stripe.

[Hasil pengujian pada 18 November 2026](https://github.com/Aldy0125/flyrank-capstone-metering-billing/blob/main/EVIDENCE.md) mencatat **145 tes lulus** dan 2 peringatan.

### [Pemantauan lingkungan dengan ESP32](https://github.com/Aldy0125/IoT_Smart_Environment_Monitoring_-_Control_System)

Saya memprogram ESP32 untuk mengirim data suhu dan kelembapan dari sensor DHT22 melalui MQTT. Perangkat juga menerima perintah untuk mengatur sudut servo, menyalakan LED, dan mengubah warna NeoPixel.

[Kode perangkat](https://github.com/Aldy0125/IoT_Smart_Environment_Monitoring_-_Control_System/blob/main/main.ino) · [Diagram rangkaian](https://github.com/Aldy0125/IoT_Smart_Environment_Monitoring_-_Control_System/blob/main/diagram.png)
