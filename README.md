# Menjalankan Web Portofolio di Docker (Nginx dan Apache)

Panduan ini berisi langkah membuat file-file yang dibutuhkan, lalu menjalankan
web portofolio di Docker memakai **nginx** dan **Apache**. Keduanya bisa
dijalankan bersamaan: nginx di port 8080 dan Apache di port 8081, sehingga
mudah dibandingkan.

## 1. Struktur folder

Sebelum mulai, folder `portofolio` berisi:

```
portofolio/
├── index.html
├── about.html
├── skills.html
├── style.css
└── foto-profil.jpg      <- foto kamu (taruh sendiri)
```

Setelah mengikuti panduan ini, akan ada 4 file tambahan:

```
portofolio/
├── ... (file di atas)
├── Dockerfile.nginx
├── Dockerfile.apache
├── .dockerignore
└── docker-compose.yml
```

## 2. Persiapan

1. Pasang Docker, lalu cek dengan perintah:

   ```
   docker --version
   docker compose version
   ```

2. Masuk ke folder portofolio:

   ```
   cd portofolio
   ```

3. Pastikan foto profil sudah ada di folder ini dengan nama
   `foto-profil.jpg`. Lakukan sebelum build supaya foto ikut masuk ke image.

## 3. Membuat file `Dockerfile.nginx`

Buat file baru bernama `Dockerfile.nginx` di dalam folder `portofolio`, lalu
isi dengan:

```
FROM nginx:1.27-alpine
COPY . /usr/share/nginx/html
EXPOSE 80
```

Penjelasan:

- `FROM nginx:1.27-alpine`: memakai web server nginx versi ringan.
- `COPY . /usr/share/nginx/html`: menyalin semua isi folder ke folder web nginx.
- `EXPOSE 80`: web berjalan di port 80 di dalam container.

## 4. Membuat file `Dockerfile.apache`

Buat file baru bernama `Dockerfile.apache` di folder yang sama, lalu isi
dengan:

```
FROM httpd:2.4-alpine
COPY . /usr/local/apache2/htdocs/
EXPOSE 80
```

Penjelasan:

- `FROM httpd:2.4-alpine`: memakai web server Apache (httpd) versi ringan.
- `COPY . /usr/local/apache2/htdocs/`: menyalin semua isi folder ke folder web
  Apache. Perhatikan lokasinya berbeda dari nginx.
- `EXPOSE 80`: web berjalan di port 80 di dalam container.

## 5. Membuat file `.dockerignore`

Buat file baru bernama `.dockerignore` (diawali titik) di folder yang sama,
lalu isi dengan:

```
Dockerfile.nginx
Dockerfile.apache
docker-compose.yml
.dockerignore
README.md
```

File ini mencegah file Docker dan README ikut tersalin ke dalam web.

## 6. Membuat file `docker-compose.yml`

Buat file baru bernama `docker-compose.yml` di folder yang sama, lalu isi
dengan:

```
services:
  nginx:
    build:
      context: .
      dockerfile: Dockerfile.nginx
    container_name: portofolio-nginx
    ports:
      - "8080:80"
    restart: unless-stopped

  apache:
    build:
      context: .
      dockerfile: Dockerfile.apache
    container_name: portofolio-apache
    ports:
      - "8081:80"
    restart: unless-stopped
```

Penjelasan:

- Ada dua service: `nginx` (port 8080) dan `apache` (port 8081).
- `dockerfile`: menentukan Dockerfile yang dipakai tiap service.
- `restart: unless-stopped`: container menyala lagi otomatis setelah restart.

## 7. Menjalankan web

### Cara 1: Docker Compose (disarankan)

Jalankan keduanya sekaligus:

```
docker compose up -d --build
```

Atau jalankan salah satu saja:

```
docker compose up -d --build nginx
docker compose up -d --build apache
```

### Cara 2: Docker biasa (tanpa file docker-compose.yml)

Nginx:

```
docker build -f Dockerfile.nginx -t portofolio-nginx .
docker run -d --name portofolio-nginx -p 8080:80 --restart unless-stopped portofolio-nginx
```

Apache:

```
docker build -f Dockerfile.apache -t portofolio-apache .
docker run -d --name portofolio-apache -p 8081:80 --restart unless-stopped portofolio-apache
```

## 8. Membuka web

- Nginx: http://localhost:8080
- Apache: http://localhost:8081

## 9. Perintah yang sering dipakai

Dengan Docker Compose:

```
docker compose ps          # cek status container
docker compose logs -f     # lihat log
docker compose down        # hentikan dan hapus container
```

Dengan Docker biasa:

```
docker ps                          # cek container yang berjalan
docker stop portofolio-nginx       # hentikan nginx
docker stop portofolio-apache      # hentikan Apache
docker rm portofolio-nginx         # hapus container nginx
docker rm portofolio-apache        # hapus container Apache
```

## 10. Setelah mengubah isi web

Docker membawa salinan file saat build, jadi setiap kali kamu mengubah HTML,
CSS, atau foto, build ulang:

```
docker compose up -d --build
```

Untuk Cara 2, hentikan dan hapus container lama, lalu ulangi `docker build`
dan `docker run` seperti di langkah 7.

## 11. Mengganti port

Kalau port 8080 atau 8081 sudah terpakai, ubah angka kiri pada `"8080:80"` atau
`"8081:80"` di `docker-compose.yml`, misalnya `"3000:80"`, lalu buka
http://localhost:3000. Angka kanan (80) jangan diubah. Untuk Cara 2, ubah
bagian `-p` dengan cara yang sama.

## 12. Kalau ada masalah

- **Halaman tidak terbuka:** cek `docker compose ps`, statusnya harus Up.
- **Port bentrok:** ganti port seperti di langkah 11.
- **Foto tidak muncul:** pastikan namanya persis `foto-profil.jpg`, lalu build ulang.
- **Perubahan tidak terlihat:** pastikan sudah build ulang, lalu refresh
  browser dengan Ctrl+F5.
- **Halaman Apache menampilkan "403 Forbidden" atau daftar kosong:** pastikan
  `index.html` ada di folder yang sama dengan Dockerfile saat build.
- **Nama file salah:** pastikan tidak ada ekstensi tambahan seperti `.txt`
  pada file Docker.
