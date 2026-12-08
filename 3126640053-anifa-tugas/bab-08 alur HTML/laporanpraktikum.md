# BAB 8 : Hardening Container, Secrets, Trivy, dan Private Registry
<div align="center">
  <img src="./aset/gambar-01.png" alt="Logo PENS">
  <h3 style="text-align: center;">Disusun Oleh : </h3>
  <p style="text-align: center;">
    <strong>Anifa Aulia Abdari (3126640053)</strong><br>
    Mata Kuliah : Workshop DevOps<br>
    Dosen Pengampu : Dr. Ferry Astika Saputra, S.T., M.Sc.<br>
  </p>
  <h3 style="text-align: center;line-height: 1.5">Politeknik Elektronika Negeri Surabaya<br>Departemen Teknik Informatika Dan Komputer<br>Program Studi Teknik Informatika<br>Kelas B - StrLJ D4 Teknik Informatika<br>2026</h3>
  <hr><hr>
</div>

# 1. Tujuan Pembelajaran dan Kompetensi Utama

Setelah menyelesaikan bab ini, diharapkan mampu :

1.  Mengidentifikasi attack surface umum Docker: root container, exposed socket, hardcoded secret, image rentan, dan resource abuse.

2.  Menerapkan non-root user, read-only filesystem, drop capabilities, dan resource limits.

3.  Memindai image dengan Trivy untuk menemukan CVE dan misconfiguration.

4.  Membangun private registry untuk push/pull image internal.

5.  Memahami posisi Docker Bench for Security sebagai audit baseline host.

# 2. Konsep Inti dan Landasan Teori

Keamanan container bukan satu kontrol tunggal, melainkan lapisan yang saling menutup celah (defense in depth). Dockerfile yang rapi tidak berarti apa-apa jika runtime memberi akses privileged, Docker socket dipasang ke container, atau registry menerima image tanpa dipindai. Ringkasan konsep yang mendasari praktikum ini:

| **Risiko**                                | **Mitigasi Utama**                                         |
|-------------------------------------------|------------------------------------------------------------|
| Container berjalan sebagai root           | User non-root, least privilege, user namespace             |
| Secret tertanam di image atau environment | Secret sebagai file, .gitignore, rotasi kredensial         |
| Image rentan CVE                          | Scan dengan Trivy, base image minimal, patch berkala       |
| Docker socket terekspos                   | Jangan mount /var/run/docker.sock tanpa kebutuhan mendesak |
| Resource habis dipakai satu container     | Limit CPU, memori, dan PID; monitoring dan alerting        |
| Registry tidak aman                       | TLS, autentikasi, otorisasi, dan scanning gate             |

## 2.1 Batas isolasi container

Container memakai kernel yang sama dengan host. Namespace dan cgroup memberi isolasi dan pembatasan, tetapi opsi seperti --privileged, host network, bind mount yang terlalu luas, atau Docker socket justru melonggarkannya. Akses ke Docker socket pada praktiknya sama dengan kendali atas host, sehingga harus diperlakukan sebagai privilege tinggi. Karena attack surface mencakup image, registry, engine, runtime, host, dan pipeline, memindai image hanya menutup sebagian risiko.

## 2.2 Hardening runtime

Non-root mengurangi dampak jika aplikasi diretas, tetapi belum cukup sendirian. Ia perlu dipadukan dengan penghapusan capability, no-new-privileges, seccomp (dan AppArmor/SELinux), root filesystem read-only, serta tmpfs untuk lokasi tulis yang memang dibutuhkan. Pendekatannya: tolak semua kemampuan dulu, uji aplikasi, lalu tambahkan hanya yang terbukti perlu. Limit CPU, memori, dan PID membatasi risiko denial-of-service dan fork bomb.

## 2.3 Keamanan image dan scanning

Tag image bisa berubah, sedangkan digest menunjuk isi yang spesifik. Multi-stage build memisahkan tool build dari runtime, dan .dockerignore mencegah file sensitif ikut ke build context. Trivy mencocokkan paket dan dependency dengan database kerentanan, serta dapat mendeteksi secret dan misconfiguration. Temuan HIGH/CRITICAL perlu ditriase sesuai konteks (apakah komponen dipakai, bisa dijangkau, ada exploit, ada kontrol pengganti), dan hasil scan yang bersih bukan jaminan aman.

## 2.4 Secret

Password, token, dan private key tidak boleh ada di repository, Dockerfile, layer image, maupun log. Secret sebagai file runtime cukup untuk lab; produksi membutuhkan secret manager dengan kontrol akses, audit, dan rotasi. Environment variable praktis tetapi mudah bocor lewat docker inspect atau output diagnostik. Pengujiannya harus mencakup kasus negatif: aplikasi gagal dengan aman tanpa secret, dan nilai secret tidak muncul di image history maupun log.

## 2.5 Private registry dan kepercayaan artefak

Registry privat belum otomatis tepercaya: ia perlu TLS, autentikasi, otorisasi per repository, retensi, backup, dan audit. Image sebaiknya dipromosikan berdasarkan digest yang sama agar yang diuji identik dengan yang dideploy. Selain scanning, organisasi memerlukan SBOM, signature, dan provenance sebagai pelengkap, bukan pengganti, review source dan uji runtime.

## 2.6 Evidence dan pemeliharaan**

Kriteria PASS diukur dari konfigurasi efektif (UID, capability, seccomp, mount, port, limit, hasil scan, digest) lewat negative test, bukan dari isi file konfigurasi saja. Konfigurasi aman bisa bergeser (drift) saat operator menambah port atau privilege sementara, dan keamanan image menurun seiring terbitnya advisori baru. Karena itu diperlukan baseline berupa policy-as-code, exception yang punya owner dan batas waktu, serta re-scan dan rebuild berkala. Hardening yang baik adalah keputusan risiko yang bisa diuji dan dipelihara, bukan kumpulan flag.

# 3. Langkah Praktikum

Praktikum membangun satu aplikasi Flask yang diperkeras, registry privat TLS, dan pipeline scan, push, serta verifikasi. Seluruh berkas ditempatkan pada ~/docker-lab/bab-8.

**Langkah A : Menyiapkan Direktori Lab**

![](aset/gambar-02.png)

## 3.1 Mempersiapkan Direktori

Membuat struktur direktori praktikum Bab 8 yang terdiri dari folder app, secrets, registry, scripts, dan reports. Folder secrets dan registry diatur dengan permission 0700 bertujuan agar hanya pemilik folder yang dapat mengakses dan melihat isinya.

![](aset/gambar-03.png)

Gambar 1. Mempersiapkan Direktori Bab 8

Struktur kerja Bab 8 berhasil dibuat dengan memisahkan direktori aplikasi, secret, aset registry, script, dan laporan. Direktori yang menyimpan secret serta aset registry diberi permission 0700 agar hanya pemilik yang dapat mengaksesnya.

**Menulis Script (3.2 - 3.13)**

![](aset/gambar-04.png)

## 3.2 Membuat File Konfigurasi Environment (.env.example)

![](aset/gambar-05.png)

Gambar 2. Isi File .env.example

File .env.example berisi template konfigurasi nama image, alamat registry, serta akun dan password sintetis. File ini berfungsi sebagai contoh konfigurasi tanpa menyimpan credential aktif.

![](aset/gambar-06.png)

Gambar 3. Konfigurasi File .env.example

Template disalin menjadi file .env untuk konfigurasi lokal, kemudian permission diatur menjadi 0600. Pembatasan ini mencegah pengguna lain membaca credential yang digunakan selama praktikum.

## 3.3 Membuat File .gitignore

![](aset/gambar-07.png)

Gambar 4. Isi File .gitignore

Aturan .gitignore mengecualikan file .env, secret aktif, private key, direktori laporan, arsip image, dan log agar data sensitif maupun artefak lokal tidak ikut masuk ke repository Git.

## 3.4 Membuat File .dockerignore

![](aset/gambar-08.png)

Gambar 5. Isi File .dockerignore

Aturan .dockerignore mengecualikan repository Git, file environment, secret, aset registry, laporan, script, cache, dan arsip dari build context sehingga data yang tidak diperlukan tidak tersalin ke image.

## 3.5 Membuat File app/requirements.txt

![](aset/gambar-09.png)

Gambar 6. Isi File app/requirements.txt

File requirements.txt menetapkan dependency aplikasi Flask dan Gunicorn pada versi tertentu agar proses instalasi dependency lebih konsisten dan dapat direproduksi.

## 3.6 Membuat Aplikasi Flask ( app/`app.py`)

![](aset/gambar-10.png)

Gambar 7. Isi File app/`app.py`

Aplikasi Flask menyediakan endpoint utama dan endpoint /health. Aplikasi membaca secret dari /run/secrets/app_secret serta menampilkan status kesiapan secret tanpa mengungkapkan nilai secret.

## 3.7 Membuat Dockerfile

![](aset/gambar-11.png)

Gambar 8. Pembuatan Dockerfile

Dockerfile menggunakan multi-stage build untuk memisahkan proses instalasi dependency dari runtime. Image akhir menjalankan aplikasi menggunakan user non-root dengan konfigurasi runtime yang lebih terbatas.

## 3.8 Membuat Secret Aplikasi

![](aset/gambar-12.png)

Gambar 9. Pembuatan Secret

Secret aplikasi dibuat menggunakan nilai acak, disimpan pada file terpisah, dan diberi permission file 0444 di dalam direktori 0700. Secret tersebut akan dipasang saat runtime, bukan disalin ke image.

## 3.9 Membuat file compose.yaml

![](aset/gambar-13.png)

Gambar 10. Konfigurasi Docker Compose

Konfigurasi Compose mendefinisikan service aplikasi, private registry, dan Trivy. Pada service aplikasi diterapkan pembatasan privilege, filesystem read-only, tmpfs, resource limit, serta pemasangan secret sebagai file.

## 3.10 Membuat Sertifikat TLS dan Akun Private Registry

![](aset/gambar-14.png)

Gambar 11. Pembuatan Aset Registry

Script menyiapkan sertifikat TLS untuk registry dan file autentikasi htpasswd dengan bcrypt. Aset ini digunakan agar akses registry melalui HTTPS memerlukan autentikasi.

## 3.11 Membuat Script Pemindaian Keamanan dengan Trivy

![](aset/gambar-15.png)

Gambar 12. Script Pemindaian Trivy

Script scan-image.sh menyimpan identitas image, membuat arsip image, menjalankan pemindaian vulnerability, secret, dan misconfiguration, menghasilkan SBOM, lalu menetapkan status security gate berdasarkan temuan HIGH/CRITICAL yang dapat diperbaiki.

## 

## 3.12 Membuat Script Push ke Private Registry

![](aset/gambar-16.png)

Gambar 13. Script Push Private Registry

Script push-registry.sh memeriksa status security gate dan kesesuaian identitas image sebelum login. Setelah itu image dikirim ke registry privat, di-pull kembali, lalu diverifikasi melalui tag dan digest.

## 3.13 Membuat Script Verifikasi Hardening Container

![](aset/gambar-17.png)

Gambar 14. Script Verifikasi Hardening

Script verify-hardening.sh menguji konfigurasi runtime yang benar-benar aktif, antara lain UID, read-only root filesystem, tmpfs, capability, NoNewPrivs, seccomp, secret, Docker socket, resource limit, health endpoint, dan autentikasi registry.

**Langkah B : Memberi Izin Eksekusi dan Validasi Statis (3.14)**

![](aset/gambar-18.png)

## 3.14 Melakukan Izin Eksekusi dan Validasi Statis

![](aset/gambar-19.png)

Gambar 15. Validasi Script dan Konfigurasi

Pemeriksaan sintaks shell, kompilasi file Python, dan validasi Docker Compose berhasil dijalankan tanpa menampilkan error. Tahap ini memastikan script dan konfigurasi dapat diproses sebelum container dijalankan.

**Langkah C : Membuat Secret, Sertifikat TLS, dan Akun Registry**

![](aset/gambar-20.png)

## 3.15 Memeriksa Permission Secret dan Sertifikat Registry

![](aset/gambar-21.png)

Gambar 16. Pemeriksaan Permission Secret dan File Registry

Hasil pemeriksaan menunjukkan direktori secret dan aset registry memiliki permission 0700, sedangkan file secret, sertifikat, private key, dan htpasswd memiliki permission 0444 sesuai rancangan praktikum.

![](aset/gambar-21.png)

Gambar 17. Pemeriksaan Sertifikat TLS Registry

Sertifikat registry berhasil diperiksa menggunakan OpenSSL. Informasi subject, issuer, masa berlaku, dan Subject Alternative Name menunjukkan sertifikat disiapkan untuk endpoint localhost.

**Langkah D : Memahami Batas Validasi TLS Docker Engine**

![](aset/gambar-22.png)

## 3.16 Memahami Validasi TLS pada Docker Engine

![](aset/gambar-23.png)

Gambar 18. Pemeriksaan Konfigurasi Insecure Registry Docker

Konfigurasi Docker Engine diperiksa untuk mengetahui daftar insecure registry. Pemeriksaan ini menjadi konteks validasi karena koneksi ke localhost dapat diperlakukan khusus oleh Docker Engine; keberhasilan TLS dibuktikan terpisah menggunakan curl dengan CA.

**Langkah E : Build Image dan Menjalankan Runtime**

![](aset/gambar-24.png)

## 3.17 Build dan Menjalankan Container

![](aset/gambar-25.png)

Gambar 19. Proses Build Docker Image Aplikasi

Image aplikasi pens-web:1.0 berhasil dibangun dari Dockerfile. Proses build menyelesaikan tahap builder dan runtime hingga image diberi tag sesuai konfigurasi APP_IMAGE.

## 3.18 Menjalankan Container

![](aset/gambar-26.png)

Gambar 20. Menjalankan Container Aplikasi dan Private Registry

Docker Compose berhasil membuat dan menjalankan container aplikasi serta registry. Status service menunjukkan aplikasi berada dalam kondisi sehat dan registry berjalan.

![](aset/gambar-27.png)

Gambar 21. Pengujian Response Aplikasi Flask

Permintaan ke endpoint aplikasi menghasilkan respons JSON dengan status running, secret_ready bernilai true, serta UID dan GID 10001. Hasil ini membuktikan aplikasi berjalan sebagai user non-root dan dapat membaca secret runtime.

**Langkah F : Menjalankan Negative Test Hardening**

![](aset/gambar-28.png)

## 3.21 Pengujian Hardening Container

![](aset/gambar-29.png)

Gambar 22. Hasil Verifikasi Hardening Container

Script verifikasi menghasilkan 13 pemeriksaan berstatus PASS. Pemeriksaan mencakup identitas non-root, read-only rootfs, tmpfs, capability, NoNewPrivs, seccomp, secret, Docker socket, resource limit, health endpoint, serta penolakan akses anonim registry.

## 3.22 Menyimpan Evidence Konfigurasi Runtime

![](aset/gambar-30.png)

Gambar 23. Penyimpanan Evidence Konfigurasi Container

Konfigurasi efektif container dan image disimpan ke direktori reports dalam bentuk app-hostconfig.json dan app-image-config.json. File ini menjadi bukti konfigurasi runtime dan metadata image yang diuji.

**Langkah G : Memindai Image dan Security Gate**

![](aset/gambar-31.png)

## 3.23 Memindai Trivy dan Security Gate 

![](aset/gambar-32.png)

Gambar 24. Hasil Pemindaian Trivy dan Security Gate Berstatus PASS.

Pemindaian Trivy selesai untuk vulnerability, secret, dan misconfiguration serta menghasilkan SBOM. Setelah dependency dan image diperbarui, security gate berstatus PASS sehingga image memenuhi kriteria untuk dipromosikan ke private registry.

**Langkah H : Menguji Registry dan Distribusi Image**

![](aset/gambar-33.png)

## 3.24 Menguji Autentikasi dan Mengisi Private Registry

![](aset/gambar-34.png)

Gambar 25. Pengujian Penolakan Akses Anonim pada Private Registry.

Permintaan HTTPS ke endpoint /v2/ menggunakan sertifikat CA yang ditentukan menghasilkan HTTP 401. Respons ini membuktikan registry menolak akses anonim sebelum pengguna melakukan autentikasi.

![](aset/gambar-35.png)

Gambar 26. Keberhasilan Push dan Pull Image pada Private Registry.

Login registry berhasil, seluruh layer image berhasil di-push, kemudian image berhasil di-pull kembali. Pemeriksaan katalog, tag, dan digest menunjukkan artefak yang tersimpan sesuai dengan image yang dipindai.

**Langkah I : Membuktikan Secret Tidak Masuk Image**

![](aset/gambar-36.png)

## 3.25 Membuktikan Secret Tidak Tertanam dalam Image.

![](aset/gambar-37.png)

Gambar 27. Pengujian Secret agar Tidak Tertanam dalam Docker Image

Pengujian pencarian nilai secret pada Docker image history dan filesystem menghasilkan PASS. Nilai secret aktif tidak ditemukan pada kedua lokasi tersebut sehingga secret tidak tertanam sebagai bagian dari image.

**Lagkah J : Cleanup**

![](aset/gambar-38.png)

## 3.25 Proses Cleanup

![](aset/gambar-39.png)

Gambar 28. Hasil Cleanup Praktikum Bab 8

Proses cleanup berhasil menghapus seluruh container, network, dan volume registry serta cache Trivy yang digunakan selama praktikum Bab 8.

# 4. Verifikasi dan Skenario Pengujian

## 4.1 Checklist Verifikasi

- [x] Container aplikasi berjalan sebagai user non-root UID/GID 10001.

- [x] Root filesystem read-only, tmpfs tersedia, seluruh capability dihapus, NoNewPrivs dan seccomp aktif.

- [x] Secret dapat dibaca aplikasi melalui file runtime dan tidak diekspos sebagai environment variable.

- [x] Docker socket tidak terpasang dan resource limit diterapkan.

- [x] Health endpoint aplikasi merespons dengan status running dan secret_ready true.

- [x] Registry menggunakan TLS dan menolak akses anonim dengan HTTP 401.

- [x] Trivy menghasilkan laporan pemindaian dan SBOM; security gate berstatus PASS.

- [x] Image berhasil di-push dan di-pull dari private registry dengan digest yang sesuai.

- [x] Nilai secret tidak ditemukan pada image history maupun filesystem image.

## 4.2 Pemetaan Bukti Pengujian

Tabel berikut merangkum kontrol keamanan yang diuji dan bukti pelaksanaannya selama praktikum Bab 8.

| **No.** | **Kriteria Pengujian**                                                                                           | **Bukti**    |
|---------|------------------------------------------------------------------------------------------------------------------|--------------|
| 1       | Struktur direktori dan konfigurasi environment disiapkan; file sensitif dikecualikan dari Git dan build context. | Gambar 1–5   |
| 2       | Aplikasi Flask, dependency, Dockerfile, secret, dan konfigurasi Compose berhasil dibuat.                         | Gambar 6–10  |
| 3       | Sertifikat TLS dan autentikasi bcrypt untuk private registry berhasil disiapkan.                                 | Gambar 11    |
| 4       | Script pemindaian Trivy, push registry, dan verifikasi hardening berhasil dibuat.                                | Gambar 12–14 |
| 5       | Validasi sintaks, konfigurasi Compose, permission secret, dan sertifikat TLS berhasil dilakukan.                 | Gambar 15–18 |
| 6       | Image aplikasi berhasil dibangun dan container aplikasi serta registry berjalan.                                 | Gambar 19–20 |
| 7       | Endpoint Flask merespons dengan UID/GID 10001 dan secret_ready true.                                             | Gambar 21    |
| 8       | Sebanyak 13 pemeriksaan hardening menghasilkan status PASS.                                                      | Gambar 22    |
| 9       | Evidence konfigurasi runtime dan image berhasil disimpan.                                                        | Gambar 23    |
| 10      | Trivy menghasilkan laporan dan SBOM serta security gate berstatus PASS.                                          | Gambar 24    |
| 11      | Registry menolak akses anonim dengan HTTP 401.                                                                   | Gambar 25    |
| 12      | Image berhasil di-push dan di-pull; tag serta digest berhasil diverifikasi.                                      | Gambar 26    |
| 13      | Nilai secret tidak ditemukan pada image history maupun filesystem image.                                         | Gambar 27    |

Berdasarkan hasil pengujian, penerapan hardening container berhasil memenuhi kontrol runtime yang diperiksa. Aplikasi berjalan sebagai user non-root, filesystem utama bersifat read-only, capability dihapus, NoNewPrivs dan seccomp aktif, secret dipasang sebagai file runtime, serta resource dibatasi. Pemindaian Trivy menghasilkan security gate PASS setelah dependency diperbarui. Private registry juga berhasil menolak akses anonim dan menerima image melalui proses push/pull dengan digest yang terverifikasi. Pengujian tambahan membuktikan nilai secret tidak ditemukan pada image history maupun filesystem image.

# 5. Evaluasi dan Latihan Mandiri

1.  Mengapa root di container tetap berbahaya meskipun bukan selalu root host?

Root di dalam container tetap berbahaya karena memiliki hak akses administratif terhadap lingkungan container. Jika terjadi celah keamanan atau container berhasil ditembus, penyerang dapat memanfaatkan hak akses tersebut untuk mengakses data, mengubah konfigurasi, atau mencoba melakukan container escape menuju host. Oleh karena itu, container sebaiknya dijalankan menggunakan user non-root untuk membatasi dampak jika terjadi serangan.

2.  Apa kelemahan menyimpan secret pada environment variable?

Secret yang disimpan melalui environment variable berisiko terekspos karena dapat terlihat melalui konfigurasi container, perintah inspeksi Docker, log aplikasi, atau proses debugging. Jika informasi tersebut bocor, pihak yang tidak berwenang dapat menggunakannya untuk mengakses layanan atau data sensitif. Penggunaan Docker Secrets atau file khusus dengan pengaturan hak akses yang terbatas lebih disarankan.

3.  Bagaimana menentukan apakah CVE harus segera diperbaiki atau dapat ditoleransi sementara?

Penentuan prioritas perbaikan CVE dapat dilakukan dengan mempertimbangkan tingkat keparahan, kemungkinan eksploitasi, dampak terhadap aplikasi, serta ketersediaan pembaruan keamanan. CVE dengan tingkat keparahan tinggi, sudah memiliki eksploitasi aktif, atau berdampak langsung pada sistem sebaiknya segera diperbaiki. Sementara itu, CVE yang risikonya rendah dan belum memiliki perbaikan dapat ditoleransi sementara dengan mitigasi, dokumentasi, penanggung jawab, dan batas waktu evaluasi.

4.  Apa perbedaan registry private biasa dan registry dengan policy scanning gate?

Registry private biasa berfungsi menyimpan dan mengelola image container secara terbatas untuk pengguna yang memiliki akses. Sementara itu, registry dengan policy scanning gate memiliki mekanisme pemeriksaan keamanan sebelum image diterima atau digunakan. Image akan dipindai untuk mendeteksi kerentanan, kemudian dibandingkan dengan kebijakan keamanan yang telah ditentukan. Jika tidak memenuhi kebijakan, proses distribusi image dapat ditolak.

5.  Mengapa Docker socket setara dengan akses administratif ke Docker host?

Docker socket memungkinkan pengguna berkomunikasi langsung dengan Docker daemon untuk mengelola container, image, volume, dan jaringan. Pengguna yang memiliki akses ke socket tersebut dapat menjalankan container dengan hak akses tinggi, memasang direktori host ke dalam container, bahkan mengakses file sistem host. Oleh karena itu, akses ke Docker socket pada dasarnya dapat memberikan kendali administratif terhadap Docker host.

# 6. Kesimpulan

1.  Praktikum Bab 8 berhasil menerapkan hardening pada aplikasi Flask berbasis container melalui user non-root UID/GID 10001, read-only root filesystem, penghapusan capability, NoNewPrivs, seccomp, tmpfs, dan pembatasan resource.

2.  Secret aplikasi dikelola sebagai file runtime dan tidak ditemukan pada image history maupun filesystem image berdasarkan pengujian yang dilakukan. File sensitif juga dikecualikan dari repository Git dan Docker build context.

3.  Pemindaian Trivy berhasil dijalankan untuk memeriksa vulnerability, secret, dan misconfiguration serta menghasilkan SBOM. Setelah dependency diperbarui dan image dibangun ulang, security gate berhasil mencapai status PASS.

4.  Private registry berhasil dikonfigurasi menggunakan TLS dan autentikasi. Registry menolak akses anonim dengan HTTP 401, sedangkan proses push dan pull berhasil dilakukan dengan verifikasi tag dan digest.

5.  Pengujian menunjukkan bahwa keamanan container perlu dibangun melalui beberapa lapisan dan dibuktikan dengan pemeriksaan konfigurasi runtime, negative test, hasil pemindaian, serta integritas artefak. Untuk penggunaan produksi, kontrol ini tetap perlu dilengkapi secret manager, rotasi credential, retensi dan audit registry, signature, provenance, serta pemindaian berkala.
