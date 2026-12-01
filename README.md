# Weekly 7

## a. Perbedaan antara Linux Kernel dan Distro

**Linux kernel** adalah inti dari sistem operasi. Ia berjalan langsung di atas perangkat keras dan bertugas:

- Manajemen proses (penjadwalan CPU, pembuatan dan penghentian proses)
- Manajemen memori (alokasi, virtual memory, swap)
- Manajemen perangkat keras melalui *device driver*
- Manajemen sistem berkas (ext4, XFS, Btrfs, dll.)
- Jaringan (TCP/IP stack) dan keamanan dasar
- Menyediakan *system call* sebagai antarmuka bagi program di user space

Kernel saja tidak cukup untuk dipakai sehari-hari karena tidak memiliki shell, utilitas, ataupun aplikasi.

**Distro (distribusi) Linux** adalah paket lengkap yang terdiri dari kernel Linux ditambah komponen lain:

- Utilitas dasar (GNU coreutils, bash, dll.)
- Init system (umumnya systemd)
- Package manager (apt, dnf, pacman, apk)
- Library sistem (glibc atau musl)
- Desktop environment atau server software
- Konfigurasi bawaan, kebijakan rilis, dan dukungan komunitas/vendor

| Aspek | Kernel | Distro |
| --- | --- | --- |
| Cakupan | Inti sistem operasi | Sistem operasi utuh |
| Dikembangkan oleh | Linus Torvalds dan kontributor kernel | Komunitas atau perusahaan (Debian, Red Hat, Canonical, dll.) |
| Dapat dipakai sendiri | Tidak | Ya |
| Contoh | Linux 6.x | Ubuntu, Debian, Fedora, Arch, Alpine, RHEL |

**Contoh:** Ubuntu 24.04 dan Debian 12 sama-sama memakai kernel Linux, tetapi versi kernel, package manager (keduanya apt, namun repositori berbeda), kebijakan rilis, dan paket bawaannya berbeda. Alpine Linux memakai musl dan apk sehingga sangat kecil, sedangkan Fedora memakai dnf dan glibc.

Perintah untuk melihat keduanya:

```bash
uname -r            # versi kernel, misal 6.8.0-45-generic
cat /etc/os-release # informasi distro
```

## b. Linux FHS beserta Penjelasan dan Contoh Kegunaannya

**FHS (Filesystem Hierarchy Standard)** adalah standar yang mengatur struktur dan fungsi direktori pada sistem Linux/Unix, sehingga lokasi berkas konsisten antar distro. Semua berawal dari root `/`.

| Direktori | Fungsi | Contoh isi/penggunaan |
| --- | --- | --- |
| `/` | Root, titik awal seluruh hierarki | Induk semua direktori |
| `/bin` | Biner perintah esensial untuk semua pengguna | `ls`, `cp`, `cat` |
| `/sbin` | Biner administrasi sistem | `fdisk`, `reboot`, `iptables` |
| `/etc` | Berkas konfigurasi sistem | `/etc/ssh/sshd_config`, `/etc/fstab`, `/etc/passwd` |
| `/home` | Direktori pribadi pengguna | `/home/budi` |
| `/root` | Home milik user root | Konfigurasi dan berkas admin |
| `/var` | Data yang berubah-ubah | `/var/log` (log), `/var/www` (web), `/var/lib/docker` |
| `/tmp` | Berkas sementara, biasanya dihapus saat reboot | Berkas cache sementara aplikasi |
| `/usr` | Program dan library pengguna (read-only secara umum) | `/usr/bin`, `/usr/lib`, `/usr/share` |
| `/usr/local` | Software yang dipasang manual | Program hasil kompilasi sendiri |
| `/opt` | Software pihak ketiga yang berdiri sendiri | `/opt/google/chrome` |
| `/dev` | Berkas perangkat | `/dev/sda`, `/dev/null` |
| `/proc` | Sistem berkas virtual informasi proses dan kernel | `/proc/cpuinfo`, `/proc/meminfo` |
| `/sys` | Informasi dan kontrol perangkat/kernel | `/sys/class/net` |
| `/boot` | Berkas boot | Kernel (`vmlinuz`), `initramfs`, GRUB |
| `/lib`, `/lib64` | Library bersama untuk biner di `/bin` dan `/sbin` | `libc.so` |
| `/mnt`, `/media` | Titik mount sementara dan media removable | USB flashdisk di `/media/user/FLASH` |
| `/run` | Data runtime sejak boot | PID file, socket |
| `/srv` | Data untuk layanan yang disediakan sistem | Data FTP atau web tertentu |

**Contoh kegunaan nyata:**

- Mengubah konfigurasi SSH: edit `/etc/ssh/sshd_config`, lalu `systemctl restart sshd`.
- Memeriksa error web server: `tail -f /var/log/nginx/error.log`.
- Menaruh situs web: `/var/www/html/index.html`.
- Melihat jumlah core CPU: `grep -c processor /proc/cpuinfo`.

## c. Sistem Permission dan Owner pada Linux

Setiap berkas dan direktori di Linux memiliki **owner (pemilik)**, **group**, dan **permission (hak akses)**. Hak akses diberikan pada tiga kelas: **user (u)** pemilik, **group (g)**, dan **others (o)**.

Contoh keluaran `ls -l`:

```
-rwxr-xr-- 1 budi developer 2048 Jan 10 10:00 script.sh
```

Bagian `-rwxr-xr--` dibaca:

- Karakter pertama: tipe (`-` berkas, `d` direktori, `l` symlink)
- `rwx` : pemilik boleh read, write, execute
- `r-x` : group boleh read dan execute
- `r--` : others hanya boleh read

**Arti permission:**

| Simbol | Angka | Pada berkas | Pada direktori |
| --- | --- | --- | --- |
| r (read) | 4 | Membaca isi | Melihat daftar isi (`ls`) |
| w (write) | 2 | Mengubah isi | Membuat, menghapus, mengganti nama berkas di dalamnya |
| x (execute) | 1 | Menjalankan sebagai program | Masuk ke direktori (`cd`) dan mengakses isinya |

Nilai oktal dijumlahkan, misal `rwx` = 4+2+1 = 7, `r-x` = 5, `r--` = 4. Jadi `rwxr-xr--` = **754**.

**Perintah penting:**

```bash
chmod 754 script.sh        # ubah permission dengan angka
chmod u+x script.sh        # tambah izin execute untuk pemilik
chmod go-w file.txt        # cabut izin write dari group dan others
chown budi file.txt        # ganti owner
chown budi:developer file.txt   # ganti owner dan group
chgrp developer file.txt   # ganti group saja
chown -R www-data:www-data /var/www/html   # rekursif
```

**Permission khusus:**

- **SUID** (`s` pada user, 4000): program berjalan dengan hak pemilik berkas. Contoh `/usr/bin/passwd` agar user biasa dapat mengubah `/etc/shadow`.
- **SGID** (2000): pada direktori, berkas baru mewarisi group direktori; pada program, berjalan dengan hak group.
- **Sticky bit** (`t`, 1000): pada direktori, hanya pemilik berkas yang dapat menghapusnya. Contoh `/tmp` (`drwxrwxrwt`).

**Umask** menentukan permission default berkas baru. Umask `022` menghasilkan berkas 644 dan direktori 755.

**Contoh kasus:** kunci privat SSH harus `chmod 600 ~/.ssh/id_rsa`, jika terlalu longgar SSH akan menolaknya.

## d. Perbedaan antara Bash, sh, dan Jenis-jenis Shell Lain

**Shell** adalah program antarmuka (CLI) yang menerjemahkan perintah pengguna ke sistem operasi, sekaligus bahasa scripting.

| Shell | Penjelasan | Ciri khas |
| --- | --- | --- |
| **sh** (Bourne Shell) | Shell asli Unix buatan Stephen Bourne; kini merupakan standar POSIX | Fitur minimal, paling portabel |
| **bash** (Bourne Again Shell) | Shell default kebanyakan distro, bagian proyek GNU | Kompatibel dengan sh, ditambah history, tab completion, array, `[[ ]]`, brace expansion |
| **dash** | Shell ringan sesuai POSIX | Dipakai sebagai `/bin/sh` di Debian/Ubuntu karena cepat |
| **zsh** | Shell modern, sangat dapat dikustomisasi | Plugin (Oh My Zsh), auto-correct, globbing kuat; default macOS |
| **fish** | Shell ramah pengguna | Autosuggestion bawaan, sintaks berbeda dari POSIX |
| **ksh** | Korn Shell | Fitur scripting lanjutan, populer di Unix komersial |
| **csh/tcsh** | Sintaks mirip bahasa C | Jarang dipakai untuk scripting |

**Perbedaan penting bash vs sh:**

- Pada banyak distro `/bin/sh` hanyalah symlink ke bash (RHEL) atau dash (Debian/Ubuntu). Bash yang dipanggil sebagai `sh` masuk mode POSIX.
- Fitur bash seperti array, `[[ ... ]]`, `source`, dan `<<<` tidak tersedia di sh murni.

Contoh script yang gagal di sh/dash tetapi jalan di bash:

```bash
#!/bin/bash
buah=(apel jeruk mangga)      # array, fitur bash
echo ${buah[1]}                # jeruk
if [[ $USER == "budi" ]]; then echo "halo"; fi
```

Jika ingin portabel, tulis dengan sintaks POSIX dan shebang `#!/bin/sh`. Perintah berguna:

```bash
echo $SHELL        # shell login saat ini
cat /etc/shells    # daftar shell yang valid
chsh -s /usr/bin/zsh   # ganti shell default
ls -l /bin/sh      # lihat sh menunjuk ke mana
```

## e. Prinsip Enkripsi pada SSH

**SSH (Secure Shell)** adalah protokol untuk akses remote dan transfer berkas yang aman (port default 22). SSH menggabungkan tiga jenis kriptografi dalam satu sesi.

### 1. Tahap negosiasi dan pertukaran kunci

Klien dan server saling bertukar versi protokol dan menyepakati algoritma. Kemudian dilakukan **key exchange** (misal Diffie-Hellman atau ECDH/Curve25519) sehingga kedua pihak menghasilkan **session key** rahasia yang sama tanpa pernah mengirimkannya melalui jaringan.

### 2. Autentikasi server (host key)

Server membuktikan identitasnya dengan **host key** (kriptografi asimetris, misal Ed25519 atau RSA). Saat pertama koneksi, klien menyimpan sidik jari (fingerprint) di `~/.ssh/known_hosts`. Jika berubah pada koneksi berikutnya, SSH memberi peringatan sebagai perlindungan terhadap serangan man-in-the-middle.

### 3. Enkripsi data sesi (simetris)

Seluruh lalu lintas dienkripsi dengan session key menggunakan cipher simetris seperti **AES-GCM** atau **ChaCha20-Poly1305**. Enkripsi simetris dipakai untuk data karena jauh lebih cepat daripada asimetris.

### 4. Integritas data

Setiap paket dilindungi **MAC** (Message Authentication Code, misal HMAC-SHA2) atau mode AEAD sehingga perubahan data di tengah jalan terdeteksi.

### 5. Autentikasi pengguna

- **Password**: kata sandi dikirim melalui kanal terenkripsi.
- **Public key**: pengguna memiliki pasangan kunci. Kunci publik ditaruh di server (`~/.ssh/authorized_keys`), kunci privat tetap di klien. Server mengirim tantangan, klien menandatanganinya dengan kunci privat, server memverifikasi dengan kunci publik. Kunci privat tidak pernah dikirim.

**Contoh praktik:**

```bash
ssh-keygen -t ed25519 -C "budi@laptop"     # buat pasangan kunci
ssh-copy-id budi@192.168.1.10               # pasang kunci publik di server
ssh budi@192.168.1.10                       # login tanpa password
ssh -L 8080:localhost:80 budi@server        # tunneling (port forwarding)
```

Dengan demikian SSH menjamin **kerahasiaan** (enkripsi), **integritas** (MAC), dan **autentikasi** (host key dan user key).

## f. Perbedaan antara HTTP dan HTTPS

**HTTP (HyperText Transfer Protocol)** adalah protokol komunikasi web antara klien (browser) dan server, berjalan di port **80**. Data dikirim sebagai teks biasa (*plaintext*) sehingga dapat disadap atau dimodifikasi pihak ketiga di jaringan.

**HTTPS (HTTP Secure)** adalah HTTP yang dibungkus oleh lapisan **TLS (Transport Layer Security)**, berjalan di port **443**.

| Aspek | HTTP | HTTPS |
| --- | --- | --- |
| Port default | 80 | 443 |
| Enkripsi | Tidak ada | Ya (TLS) |
| Sertifikat digital | Tidak perlu | Wajib (dari CA) |
| Integritas data | Tidak terjamin | Terjamin |
| Verifikasi identitas server | Tidak | Ya |
| Indikator browser | "Not secure" | Ikon gembok |
| Performa | Sedikit lebih ringan | Overhead kecil, terbantu HTTP/2 dan HTTP/3 |
| SEO | Kurang baik | Menjadi sinyal peringkat positif |

**Cara kerja singkat TLS handshake:**

1. Klien mengirim *ClientHello* (versi TLS dan cipher yang didukung).
2. Server membalas dengan sertifikat digital dan kunci publiknya.
3. Klien memverifikasi sertifikat terhadap Certificate Authority tepercaya (misal Let's Encrypt).
4. Kedua pihak menyepakati session key (key exchange).
5. Data HTTP selanjutnya dienkripsi simetris.

**Contoh bahaya HTTP:** pada WiFi publik, penyerang dapat membaca username dan password dari form login yang memakai HTTP. Dengan HTTPS, isi tersebut tidak terbaca.

**Contoh penerapan:** mendapatkan sertifikat gratis dengan Certbot:

```bash
sudo certbot --nginx -d contoh.com -d www.contoh.com
```

## g. Docker OCI Compliance Standard

**OCI (Open Container Initiative)** adalah proyek di bawah Linux Foundation (didirikan 2015 oleh Docker dan pihak lain) yang membuat **standar terbuka** untuk format dan runtime container agar tidak terkunci pada satu vendor.

OCI memiliki tiga spesifikasi utama:

1. **Runtime Specification (runtime-spec)**: mendefinisikan cara menjalankan *filesystem bundle* sebagai container, termasuk konfigurasi proses, namespace, cgroup, mount, dan siklus hidup (create, start, kill, delete). Implementasi referensinya adalah **runc**.
2. **Image Specification (image-spec)**: mendefinisikan format image container, yaitu *manifest*, *image index*, *config*, dan *layer* (berupa tar yang di-hash dengan digest SHA-256).
3. **Distribution Specification (distribution-spec)**: mendefinisikan API untuk mendistribusikan image melalui registry (push dan pull).

**Arti "OCI compliant":** sebuah tool dikatakan patuh OCI jika image dan runtime-nya mengikuti spesifikasi di atas, sehingga **image yang dibuat oleh satu tool dapat dijalankan oleh tool lain**.

**Contoh:**

- Image yang dibangun dengan Docker dapat dijalankan oleh Podman, containerd, atau CRI-O, begitu juga sebaliknya (Buildah, Kaniko).
- Docker Engine memakai containerd, yang memakai runc (OCI runtime).
- Kubernetes menjalankan container melalui CRI dengan runtime yang OCI compliant.

```bash
docker build -t myapp:1.0 .
docker save myapp:1.0 -o myapp.tar        # arsip image
podman load -i myapp.tar                   # tetap bisa dimuat di Podman
```

Manfaatnya: **interoperabilitas, portabilitas, bebas vendor lock-in, dan ekosistem tool yang beragam**.

## h. Perbedaan antara Container dan VM

**Virtual Machine (VM)** memvirtualisasi **perangkat keras**. Hypervisor (VMware ESXi, KVM, Hyper-V, VirtualBox) membuat mesin virtual yang masing-masing memiliki **guest OS lengkap beserta kernel sendiri**.

**Container** memvirtualisasi pada tingkat **sistem operasi**. Semua container **berbagi kernel host** dan diisolasi memakai fitur kernel Linux: **namespaces** (isolasi proses, jaringan, mount, dll.) dan **cgroups** (pembatasan CPU, memori, I/O).

| Aspek | Container | Virtual Machine |
| --- | --- | --- |
| Tingkat virtualisasi | OS (berbagi kernel host) | Perangkat keras (kernel sendiri) |
| Ukuran | Puluhan hingga ratusan MB | Beberapa GB |
| Waktu start | Detik atau kurang | Menit |
| Penggunaan resource | Ringan | Lebih berat (RAM dan CPU untuk guest OS) |
| Isolasi | Lebih lemah (kernel dipakai bersama) | Lebih kuat (kernel terpisah) |
| Portabilitas | Sangat tinggi | Lebih rendah (image besar) |
| Kepadatan per host | Tinggi | Rendah |
| OS tamu | Harus sesuai kernel host (Linux di Linux) | Bisa OS apa saja (Windows di Linux host) |
| Contoh tool | Docker, Podman, LXC | KVM, VMware, VirtualBox |

**Contoh kasus:**

- Menjalankan 50 microservice Nginx/Node.js pada satu server: lebih efisien dengan container.
- Menjalankan Windows Server di atas host Linux, atau butuh isolasi keamanan tinggi (multi-tenant tak tepercaya): gunakan VM.
- Praktik umum: container dijalankan **di dalam VM** (misal pada cloud) untuk mendapat kelebihan keduanya.

```bash
docker run -d --name web -p 8080:80 nginx   # siap dalam hitungan detik
```

## i. Definisi dan Manfaat dari Image Layer pada Docker

**Image Docker** terdiri dari kumpulan **layer** yang bersifat **read-only** dan ditumpuk. Setiap instruksi yang mengubah filesystem di `Dockerfile` (`FROM`, `RUN`, `COPY`, `ADD`) menciptakan satu layer baru berisi perbedaan (*diff*) terhadap layer sebelumnya. Ketika container dijalankan, Docker menambahkan satu **layer writable** (container layer) di atas layer image menggunakan *union filesystem* (misal OverlayFS). Prinsipnya **copy-on-write**: berkas dari layer bawah disalin ke layer writable hanya saat diubah.

**Contoh Dockerfile:**

```dockerfile
FROM node:20-alpine      # layer dasar (base image)
WORKDIR /app
COPY package*.json ./    # layer: berkas dependency
RUN npm install          # layer: hasil instalasi dependency
COPY . .                 # layer: kode aplikasi
CMD ["node", "server.js"]
```

Perintah `docker history myapp:1.0` menampilkan layer-layernya.

**Manfaat image layer:**

1. **Efisiensi penyimpanan**: layer yang sama (misal base image `node:20-alpine`) hanya disimpan sekali dan dipakai bersama banyak image.
2. **Pull dan push lebih cepat**: hanya layer yang belum ada di mesin atau registry yang ditransfer.
3. **Build cache**: jika sebuah instruksi dan input-nya tidak berubah, layer di-cache. Karena itu `COPY package*.json` dan `RUN npm install` ditempatkan sebelum `COPY . .` agar dependency tidak diinstal ulang tiap kode berubah.
4. **Immutability dan reprodusibilitas**: layer read-only diidentifikasi dengan hash (digest), sehingga isinya terverifikasi.
5. **Isolasi dan start cepat**: banyak container dari satu image hanya menambah layer writable tipis.

**Tips optimasi:** gabungkan perintah terkait dalam satu `RUN` (misal `apt-get update && apt-get install -y ... && rm -rf /var/lib/apt/lists/*`), urutkan dari yang jarang berubah ke yang sering berubah, dan gunakan *multi-stage build* untuk memperkecil ukuran image.

## j. Kegunaan Docker Volume dan Network beserta Contohnya

### Docker Volume

Secara default data di dalam container **hilang** ketika container dihapus. **Volume** adalah mekanisme penyimpanan **persisten** yang dikelola Docker (disimpan di `/var/lib/docker/volumes/`) dan terpisah dari siklus hidup container.

**Kegunaan:**

- Menyimpan data yang harus bertahan (database, upload pengguna)
- Berbagi data antar container
- Backup dan migrasi data yang mudah
- Performa I/O lebih baik daripada *writable layer*

**Jenis mount:** *named volume* (dikelola Docker), *bind mount* (memetakan direktori host, cocok untuk development), dan *tmpfs* (di memori).

```bash
docker volume create dbdata
docker run -d --name mysql \
  -e MYSQL_ROOT_PASSWORD=rahasia \
  -v dbdata:/var/lib/mysql \
  mysql:8

# Container dihapus, data tetap ada
docker rm -f mysql
docker run -d --name mysql2 -e MYSQL_ROOT_PASSWORD=rahasia -v dbdata:/var/lib/mysql mysql:8

# Bind mount untuk development
docker run -d -p 8080:80 -v $(pwd)/html:/usr/share/nginx/html:ro nginx
```

### Docker Network

**Network** mengatur komunikasi antar container, host, dan dunia luar.

| Driver | Fungsi |
| --- | --- |
| **bridge** (default) | Jaringan privat pada satu host; container pada *user-defined bridge* dapat saling memanggil lewat **nama container** (DNS internal) |
| **host** | Container memakai network stack host langsung (tanpa isolasi jaringan) |
| **none** | Tanpa jaringan |
| **overlay** | Menghubungkan container antar beberapa host (Swarm) |
| **macvlan** | Container mendapat MAC/IP sendiri di jaringan fisik |

**Contoh:** aplikasi web yang terhubung ke database pada jaringan privat, hanya web yang dibuka ke luar.

```bash
docker network create appnet
docker run -d --name db --network appnet -v dbdata:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=rahasia mysql:8
docker run -d --name web --network appnet -p 8080:80 myapp:1.0
# Di dalam 'web', database diakses dengan host "db", misal db:3306
```

**Contoh Docker Compose gabungan volume dan network:**

```yaml
services:
  web:
    image: myapp:1.0
    ports: ["8080:80"]
    networks: [appnet]
    depends_on: [db]
  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: rahasia
    volumes: [dbdata:/var/lib/mysql]
    networks: [appnet]
volumes:
  dbdata:
networks:
  appnet:
```
## k. Definisi dan Tujuan dari Web Server dan Reverse Proxy

### Web Server

**Web server** adalah perangkat lunak (dan komputer yang menjalankannya) yang menerima permintaan HTTP/HTTPS dari klien dan mengembalikan respons, seperti berkas HTML, CSS, JavaScript, gambar, atau hasil dari aplikasi. Contoh: **Nginx, Apache HTTP Server, Caddy, LiteSpeed**.

**Tujuan dan fungsi:**

- Menyajikan konten statis secara efisien
- Meneruskan permintaan dinamis ke aplikasi backend (PHP-FPM, Node.js, Python/Gunicorn)
- Menangani HTTPS/TLS, kompresi, caching, dan logging
- Menyediakan *virtual host* sehingga satu server melayani banyak domain

### Reverse Proxy

**Reverse proxy** adalah server perantara yang berada **di depan satu atau beberapa server backend**. Klien hanya berkomunikasi dengan reverse proxy, lalu proxy meneruskan permintaan ke backend yang sesuai dan mengembalikan responsnya. Ini berbeda dengan *forward proxy* yang berada di sisi klien (menyembunyikan identitas klien), sedangkan reverse proxy berada di sisi server (menyembunyikan dan melindungi backend).

**Tujuan dan manfaat:**

1. **Load balancing**: membagi trafik ke beberapa server backend.
2. **Keamanan**: backend tidak terekspos langsung, dapat memasang rate limiting dan WAF.
3. **TLS termination**: proxy menangani HTTPS sehingga backend cukup memakai HTTP.
4. **Caching dan kompresi**: mengurangi beban backend dan mempercepat respons.
5. **Routing berbasis domain atau path**: satu IP dan port 443 melayani banyak aplikasi.
6. **Kemudahan skala dan maintenance**: backend dapat ditambah atau diganti tanpa mengubah alamat publik.


