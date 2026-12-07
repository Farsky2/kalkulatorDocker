# farid2_komputasi - Kalkulator Sederhana dengan Docker

Tugas Komputasi Kelas RPL - Pilihan 2: Containerisasi Menggunakan Docker

**Nama:** Farid Kasyfil Aziz
**NIM:** (2455208059)
**Kelas:** RPL

---

## 1. Deskripsi Aplikasi

Aplikasi ini adalah **kalkulator sederhana berbasis web** yang dibuat dengan HTML, CSS, dan JavaScript. Kalkulator mendukung operasi tambah (+), kurang (−), kali (×), bagi (÷), persen (%), titik desimal, hapus satu karakter (⌫), dan hapus semua (C). Kalkulator juga bisa dipakai lewat keyboard.

Aplikasi dijalankan di dalam **Docker container** menggunakan web server **Nginx**, lalu diakses lewat browser di `http://localhost:8080`.

## 2. Struktur Folder

```
farid2_komputasi/
├── index.html      # tampilan dan logika kalkulator
├── Dockerfile      # instruksi untuk membuat Docker image
├── .dockerignore   # file yang tidak ikut dimasukkan ke image
├── README.md       # dokumentasi
└── screenshots/    # bukti hasil percobaan
```

## 3. Penjelasan Dockerfile

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

| Baris | Penjelasan |
|---|---|
| `FROM nginx:alpine` | Menentukan image dasar, yaitu Nginx versi alpine yang ukurannya kecil. Nginx berfungsi sebagai web server untuk menyajikan file HTML. |
| `COPY index.html /usr/share/nginx/html/index.html` | Menyalin file kalkulator dari komputer ke folder default Nginx di dalam image, sehingga otomatis ditampilkan ketika web server dibuka. |
| `EXPOSE 80` | Menandai bahwa container menggunakan port 80. Port ini nantinya dihubungkan ke port komputer saat container dijalankan. |

Aplikasi ini tidak memerlukan `CMD` karena image Nginx sudah memiliki perintah bawaan untuk menjalankan web server.

## 4. Langkah Build dan Run

**Prasyarat:** Docker Desktop sudah terpasang dan berjalan.

**1. Build image**
```bash
docker build -t farid2_komputasi .
```
Perintah ini membaca `Dockerfile` di folder saat ini lalu membuat image bernama `farid2_komputasi`.

**2. Jalankan container**
```bash
docker run -d -p 8080:80 --name kalkulator-farid farid2_komputasi
```

Penjelasan opsi:
- `-d` : menjalankan container di latar belakang (detached).
- `-p 8080:80` : meneruskan port 8080 di komputer ke port 80 di dalam container.
- `--name kalkulator-farid` : memberi nama pada container.

**3. Cek container berjalan**
```bash
docker ps
```

**4. Buka di browser**

```
http://localhost:8080
```

**5. Menghentikan dan menghapus container**
```bash
docker stop kalkulator-farid
docker rm kalkulator-farid
```

## 5. Hasil Pengujian

Pengujian dilakukan sendiri pada komputer Windows dengan Docker Desktop.

### a. Build image dan menjalankan container
Build berhasil (`FINISHED`) dan image diberi nama `farid2_komputasi:latest`. Container berhasil dibuat, ditandai dengan keluarnya ID container.

![Build dan run](screenshots/01-build-run.png)

### b. Cek container dengan `docker ps`
Container `kalkulator-farid` berstatus `Up` dengan port `0.0.0.0:8080->80/tcp`.

![docker ps](screenshots/02-docker-ps.png)

### c. Tampilan di Docker Desktop
Container `kalkulator-farid` berstatus running dengan port `8080:80`.

![Docker Desktop Containers](screenshots/03-docker-desktop-containers.png)

### d. Aplikasi di browser
Kalkulator berhasil diakses di `localhost:8080`. Pengujian perhitungan `12 × 5` menghasilkan `60`, sesuai yang diharapkan.

![Browser localhost](screenshots/04-browser-localhost.png)

### Ringkasan pengujian

| No | Pengujian | Hasil |
|---|---|---|
| 1 | `docker build` membuat image | Berhasil |
| 2 | `docker run` menjalankan container | Berhasil |
| 3 | `docker ps` menampilkan container aktif | Berhasil |
| 4 | Akses `localhost:8080` di browser | Berhasil |
| 5 | Perhitungan `12 × 5` | Hasil `60` (benar) |

## 6. Kesimpulan

Aplikasi kalkulator sederhana berhasil dikemas dan dijalankan menggunakan Docker. Dengan Dockerfile, proses pembuatan image bisa diulang dengan perintah yang sama tanpa harus memasang web server secara manual. Aplikasi berjalan terisolasi di dalam container dan dapat diakses melalui `localhost:8080`. Hal ini menunjukkan bahwa Docker membuat aplikasi lebih mudah dijalankan secara konsisten di komputer mana pun yang memiliki Docker.

## 7. Referensi

- Docker Documentation. https://docs.docker.com
- Dockerfile reference. https://docs.docker.com/reference/dockerfile/
- Nginx Official Image, Docker Hub. https://hub.docker.com/_/nginx
