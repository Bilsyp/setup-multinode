# 🚀 Panduan Lengkap Instalasi Multinode NDN (Ubuntu 24.04 LTS)

---

## 1. Persiapan Sistem & Virtualisasi

**Tujuan:**
Membuat lingkungan virtual yang konsisten agar komunikasi antar node NDN berjalan lancar dan mudah dikelola.

**Komponen Utama:**

- **OS:** Ubuntu 24.04 LTS
- **Virtualisasi:** VirtualBox
- **Jumlah Node:** 2 atau 3 (3 direkomendasikan untuk simulasi topologi)
- **Jaringan:** Semua node dalam satu subnet
- **Spesifikasi Minimum per Node:**
  - RAM: 2 GB
  - Storage: 10 GB
  - CPU: 1 core (2 core lebih baik)

**Langkah Praktis:**

1. Buat VM baru di VirtualBox (Linux, Ubuntu 64-bit, RAM 2GB, Storage 10GB).
2. Instal Ubuntu 24.04 dan aktifkan OpenSSH Server agar mudah remote.
3. Update sistem agar stabil:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
4. Pastikan semua node bisa saling `ping` untuk cek konektivitas.

> **Tips:** Setelah 1 VM selesai, clone untuk node lain agar setup identik dan hemat waktu.

---

## 2. Instalasi Sistem Pendukung & Remote Access

**Tujuan:**
Menyiapkan web server, repository eksternal, dan akses SSH agar administrasi node mudah.

**Paket Wajib (setiap node):**

- nginx (web server & debug traffic)
- software-properties-common (kelola repo eksternal)
- openssh-server (akses remote)

**Langkah Instalasi:**

1. Update paket:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
2. Install semua paket pendukung:
   ```bash
   sudo apt install -y nginx software-properties-common openssh-server
   ```
3. Aktifkan dan cek status OpenSSH Server:
   ```bash
   sudo systemctl enable ssh
   sudo systemctl start ssh
   sudo systemctl status ssh
   ```
   Status harus `active (running)`.
4. Remote node dari host:
   - **Windows:** Bitvise SSH Client (opsional)
   - **Linux/Mac/Windows:**
     ```bash
     ssh username@IP_NODE
     ```

---

## 3. Instalasi NDN (NFD, Tools, NLSR)

**Tujuan:**
Mengaktifkan NFD untuk forwarding Interest/Data antar node, menyediakan tools CLI untuk pengujian, dan membuat environment NDN siap pakai.

**Paket yang Diinstal:**

- nfd-all (NFD daemon & komponen utama)
- ndn6-tools (tools generasi baru)
- ndn-tools (tools klasik)

**Langkah Instalasi:**

1. Tambahkan repo nightly NFD:
   ```bash
   echo "deb [arch=amd64 trusted=yes] https://nfd-nightly-apt.ndn.today/ubuntu noble main" \
   | sudo tee /etc/apt/sources.list.d/nfd-nightly.list
   ```
2. Update paket:
   ```bash
   sudo apt update
   ```
3. Install NDN:
   ```bash
   sudo apt install -y nfd-all ndn6-tools ndn-tools
   ```
4. Aktifkan NFD:
   ```bash
   sudo systemctl enable nfd
   sudo systemctl start nfd
   ```
5. Verifikasi instalasi:
   ```bash
   sudo systemctl status nfd
   nfd-status
   nfdc face list
   nfdc fib list
   ```
   Semua perintah harus berjalan tanpa error.

---

### 3.5 Instalasi NLSR (Routing NDN)

**Tujuan:**
Mengaktifkan NLSR agar prefix terdeteksi otomatis dan routing antar node berjalan tanpa konfigurasi manual FIB.

**Paket:**

- nlsr
- nlsr-doc (opsional)

**Langkah Instalasi:**

1. Install NLSR:
   ```bash
   sudo apt install -y nlsr
   ```

---

# 🛡️ NLSR Security Setup (Penjelasan & Diagram)

## 1. Konsep Identitas NDN

Setiap entitas (root, site, operator, router) punya identitas unik berbentuk prefix nama. Identitas ini digunakan untuk:

- Menandatangani update routing
- Memvalidasi LSDB
- Menentukan otoritas perubahan topologi
- Mencegah node palsu

Identitas = "KTP digital" node, lengkap dengan kunci & sertifikat.

## 2. Chain of Trust (Hierarki Trust)

Urutan trust:

```
Root → Site → Operator → Router
```

Setiap entitas punya:

- Identity prefix
- Public/private key
- Certificate

Router baru sah jika:

- Identitas valid
- Sertifikat ditandatangani Operator
- Operator disahkan Site
- Site disahkan Root

## 3. Diagram Chain of Trust

```
+--------------------+
|        ROOT        |
|  (Trusted Anchor)  |
+---------+----------+
          |
          v
+--------------------+
|        SITE        |
|   (Domain Level)   |
+---------+----------+
          |
          v
+--------------------+
|      OPERATOR      |
|  (Manages Routers) |
+---------+----------+
          |
          v
+--------------------+
|      ROUTER X      |
|  (Runs NLSR Daemon)|
+--------------------+
```

**Certificate Signing Flow:**

- ROOT → SITE Certificate
- SITE → OPERATOR Certificate
- OPERATOR → Router Certificate

## 4. Contoh Struktur Identitas

Router X:

```
/ndn/site-x/operator-y/router-x
```

Key:

```
/ndn/site-x/operator-y/router-x/KEY/...
```

Certificate:

```
/ndn/site-x/operator-y/router-x/KEY/.../cert
```

## 5. Pentingnya Identitas di Security

- Semua data (termasuk update routing) harus ditandatangani
- Router hanya menerima update dari identitas trusted
- Tanpa identitas + sertifikat, router dianggap tidak sah
- Sistem ini mencegah sabotase & node palsu

## 6. Kenapa Hierarki Dipisah?

- Root: sumber kepercayaan tertinggi
- Site: domain jaringan (kampus/ISP)
- Operator: admin router
- Router: perangkat NLSR

Semua bisa dijalankan di satu mesin untuk testing.

## 7. Fungsi Security di NLSR

- Signing LSAs (Link State Advertisements)
- Autentikasi update topologi
- Validasi info routing dari tetangga
- Mencegah LSDB palsu
- Menjaga integritas FIB & RIB

## 8. Diagram Alur Update Routing

```
Router X (signed LSA)
       |
       v
Router Neighbor (verify cert)
       |
       v
Update accepted → masuk LSDB → hitung ulang FIB
```

Jika sertifikat tidak valid:

```
Router X -> (Invalid Signature)
       |
       v
Neighbor drops the LSA (ignored)
```

---

# ⚡ Otomatisasi Pembuatan Key & Sertifikat NDN

Script berikut akan membuat dan menginstal key serta sertifikat untuk Root, Site, Operator, dan Router secara otomatis.

```bash
#!/bin/bash
set -e

echo "==========================================="
echo "         AUTO NDN CERTIFICATE SETUP"
echo "==========================================="
echo ""

### 1. ROOT SERVER ###
echo "[ROOT] Generate Root Key..."
ndnsec-key-gen /ndn/ > root.key

echo "[ROOT] Generate Root Certificate..."
ndnsec-cert-dump -i /ndn/ > root.cert

echo "[ROOT] Install Root Certificate..."
ndnsec-cert-install -f root.cert
echo "[ROOT] DONE"
echo ""


### 2. SITE SERVER ###
echo "[SITE] Generate Site Key..."
ndnsec-key-gen /ndn/edu/uaslp > site.key

echo "[SITE] Generate Site Certificate (signed by Root)..."
ndnsec-cert-gen -s /ndn/ site.key > site.cert

echo "[SITE] Install Site Certificate..."
ndnsec-cert-install -f site.cert
echo "[SITE] DONE"
echo ""


### 3. OPERATOR SERVER ###
echo "[OPERATOR] Generate Operator Key..."
ndnsec-key-gen /ndn/edu/uaslp/%C1.Operator/op > op.key

echo "[OPERATOR] Generate Operator Certificate (signed by Site)..."
ndnsec-cert-gen -s /ndn/edu/uaslp op.key > op.cert

echo "[OPERATOR] Install Operator Certificate..."
ndnsec-cert-install -f op.cert
echo "[OPERATOR] DONE"
echo ""


### 4. ROUTER SERVER ###
echo "[ROUTER] Generate Router Key..."
ndnsec-key-gen /ndn/edu/uaslp/%C1.Router/routerX > routerX.key

echo "[ROUTER] Generate Router Certificate (signed by Operator)..."
ndnsec-cert-gen -s /ndn/edu/uaslp/%C1.Operator/op routerX.key > routerX.cert

echo "[ROUTER] Install Router Certificate..."
ndnsec-cert-install -f routerX.cert
echo "[ROUTER] DONE"
echo ""


echo "==========================================="
echo "      SEMUA KEY & CERTIFICATE SUKSES!"
echo "==========================================="
```

**Cara menjalankan script:**

```bash
chmod +x {nama-file}.sh
./{nama-file}.sh
```

**Output jika berhasil:**

```bash
ndnsec-list
pib-sqlite3:
├── /ndn
├── /ndn/edu/uaslp
├─* /ndn/edu/uaslp/%C1.Router/routerX
└── /ndn/edu/uaslp/%C1.Operator/op
```

---

# 🔗 Menghubungkan Node dengan NLSR

**Langkah Membuat Face antar Node:**

```bash
nfdc face create udp4://<remote-ip-address>
```

**Uji Koneksi antar Node:**

1. Jalankan server ping di node tujuan:
   ```bash
   ndnpingserver /testing
   ```
2. Buat route untuk prefix `/testing`:
   ```bash
   nfdc route add /testing <face-id>
   ```
3. Jalankan ping dari node lain:
   ```bash
   ndnping /testing
   ```
   - Jika response **content**: node terhubung
   - Jika **nack**: node belum terhubung

---

# ⚙️ Konfigurasi NLSR

**Edit file konfigurasi NLSR:**

```bash
sudo nano /etc/ndn/nlsr.conf
```

**Bagian yang perlu diubah:**

- Identitas router
- Daftar neighbor (face dan IP tetangga)
- Prefix yang diiklankan
- Security (sertifikat dan trust anchor)

**Contoh konfigurasi:**

```bash
; AT general SECTION:
{
  network /ndn/                    ; nama jaringan
  site /edu/uaslp                  ; nama site
  router /%C1.Router/router1       ; nama router
}

; AT neighbors SECTION:
neighbors
{
  neighbor
  {
    name /ndn/edu/uaslp/%C1.Router/router2   ; router tetangga
    face-uri  udp://140.220.80.124           ; alamat face
    link-cost 30                             ; biaya link
  }
}

; AT advertising SECTION:
advertising
{
  prefix /ndn/edu/uaslp/office/bldg1         ; prefix yang diiklankan
  prefix /ndn/edu/uaslp/office/bldg2         ; untuk router1
}

; AT security SECTION:
security
{
  validator
  {
    ...
    trust-anchor
    {
      type file
      file-name "root.cert"        ; file sertifikat root
    }
  }

  prefix-update-validator
  {
    ...
    trust-anchor
    {
      type file
      file-name "site.cert"        ; file sertifikat site
    }
  }

  cert-to-publish "root.cert"      ; file sertifikat root
  cert-to-publish "site.cert"      ; file sertifikat site
  cert-to-publish "op.cert"        ; file sertifikat operator
  cert-to-publish "router1.cert"   ; file sertifikat router1
}
```

> **Catatan:**

- Edit bagian identitas, face, dan target router sesuai node masing-masing.
- Konfigurasi ini dilakukan di setiap node.

**Jalankan NLSR:**

```bash
nlsr -f /etc/ndn/nlsr.conf
```

---

**Selamat!**
Dokumentasi setup NDN multinode Anda kini lebih terstruktur, mudah dipahami, dan siap digunakan untuk eksperimen maupun produksi.
