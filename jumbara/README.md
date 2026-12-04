# Aplikasi Data Peserta JUMBARA PMR

Aplikasi web untuk mengelola data siswa peserta JUMBARA PMR XII PMI Kabupaten Pemalang Tahun 2026 (SMP Negeri 1 Moga).

## Fitur Utama

### Halaman Siswa (`index.html`)
- Tampilan **mobile-friendly** (responsive untuk HP)
- Login cukup dengan **NISN** (NISN berfungsi sebagai PIN login)
- Data ditampilkan dalam mode **READ-ONLY** (tidak bisa langsung diedit)
- Tombol **"Edit Data"** → field menjadi bisa diubah
- Tombol **"Update Data"** → menyimpan perubahan ke spreadsheet
- **TIDAK ada fitur cetak surat** di halaman siswa (cetak hanya di admin)
- Session tersimpan (tidak perlu login ulang saat pindah halaman)

### Halaman Admin (`admin.html`)
- Login dengan PIN admin (default: **333**)
- Dashboard statistik (total siswa, L/P, data lengkap)
- Daftar semua siswa dengan **search** & **filter** (kelas, jenis kelamin)
- Edit data siswa via **drawer panel** (Edit → Update)
- **Menu "Cetak Surat Izin"** — menu khusus di sidebar untuk generate surat izin ortu (PDF) per siswa:
  - Tabel daftar siswa dengan tombol **"Cetak Surat"** per baris (cetak 1 siswa)
  - Tombol **"Cetak Rekap Total"** di toolbar — cetak semua surat sekaligus jadi 1 PDF multi-halaman (1 surat per halaman)
  - Search & filter (kelas, jenis kelamin)
  - Indikator data belum lengkap (⚠) — surat tetap bisa dicetak dengan field kosong ditandai `..........`
  - File PDF langsung diunduh ke komputer/HP admin
- Konfigurasi:
  - **Sync daftar anggota** dari sheet JUMBARA ke CONFIG (NISN terdaftar)
  - Lihat daftar anggota terdaftar (nama + NISN sebagai PIN)
  - Ganti PIN admin
- Responsive (desktop & mobile)

### Backend (`Kode.gs`)
- Google Apps Script (bound to spreadsheet)
- **Auto-sync daftar anggota** dari sheet JUMBARA ke CONFIG (nama + NISN)
- Verifikasi login siswa berdasarkan NISN terdaftar
- Verifikasi login admin berdasarkan PIN admin
- CRUD data siswa
- Generate PDF surat izin (hanya admin)
- Trigger `onOpen` untuk auto-sync & menu custom di spreadsheet

---

## Struktur File

```
.
├── index.html       # Halaman siswa (upload ke GitHub Pages)
├── admin.html       # Halaman admin (upload ke GitHub Pages)
├── Kode.gs          # Backend Google Apps Script (paste di spreadsheet)
└── README.md        # Dokumen ini
```

---

## Model Autentikasi

### Siswa (Anggota)
- **Login**: masukkan NISN (NISN = PIN login)
- Sistem cek: apakah NISN ada di daftar anggota di sheet CONFIG?
- Jika ada → siswa bisa lihat & update datanya sendiri
- Jika tidak ada → error "NISN tidak terdaftar sebagai anggota"
- Siswa hanya bisa update data miliknya sendiri (NISN target = NISN login)

### Admin
- **Login**: masukkan PIN admin (default: **333**)
- Admin bisa lihat & edit semua siswa
- Admin bisa generate surat izin untuk siswa mana saja
- Admin bisa sync daftar anggota & ganti PIN admin

### Sheet CONFIG (auto-generated)
Struktur:
```
   A              B
1  ADMIN_PIN      333
2  (kosong, pemisah)
3  NAMA           NISN      (header)
4  ILHAM DWI...   0112969023
5  MUHAMMAD...    123463499
6  ...
```

---

## Cara Setup (LANGKAH DEMI LANGKAH)

### 1. Spreadsheet
Spreadsheet ID sudah di-hardcode di `Kode.gs`:
```
1hMxDZho-cIzh0tjMijzvsr5htnjnCOBdoObQHAPh2sw
```
- Pastikan sheet bernama **`JUMBARA`** berisi data siswa (header baris 1 sudah benar).
- Sheet **`CONFIG`** akan dibuat otomatis saat fungsi `setupConfigSheet` dijalankan.

### 2. Pasang Google Apps Script
1. Buka spreadsheet di Google Sheets
2. Menu **Extensions → Apps Script**
3. Hapus kode `Code.gs` default, **paste seluruh isi `Kode.gs`** dari zip ini
4. Klik **Save** (Ctrl+S)

### 3. Inisialisasi CONFIG Sheet (PENTING - sekali saja)
1. Di editor Apps Script, pilih fungsi **`setupConfigSheet`** dari dropdown fungsi
2. Klik **Run**
3. Berikan permission saat diminta:
   - Warning "Authorization required" → klik **Review permissions**
   - Pilih akun Google Anda
   - Klik **Advanced** → **Go to project (unsafe)** → **Allow**
4. Setelah berjalan, cek sheet **`CONFIG`** di spreadsheet. Anda akan melihat:
   ```
   A1: ADMIN_PIN   B1: 333
   A3: NAMA         B3: NISN
   A4: <nama siswa 1>   B4: <NISN siswa 1>
   A5: <nama siswa 2>   B5: <NISN siswa 2>
   ...
   ```
5. Daftar anggota otomatis ter-sync dari sheet JUMBARA (siswa yang punya NISN valid).

### 4. Deploy sebagai Web App
1. Di editor Apps Script, klik **Deploy → New deployment**
2. Klik ikon roda gigi → **Web app**
3. Isi:
   - **Description**: `JUMBARA PMR App v1.1`
   - **Execute as**: **Me** (akun Anda)
   - **Who has access**: **Anyone** (penting agar bisa diakses dari GitHub Pages)
4. Klik **Deploy**
5. **Copy URL Web App** yang muncul.

URL Web App sudah pre-set di HTML:
```
https://script.google.com/macros/s/AKfycbyfMBwKBWajxMLePgoLjCDbC7V7cxOkivLMfiWNhFxvZxKmjXeuORe7aLQtU5boi-nElA/exec
```
Jika URL ini sudah benar (sudah Anda deploy), tidak perlu mengubah apa pun di HTML. Jika Anda deploy ulang dan dapat URL baru, ganti variabel `GAS_URL` di `index.html` dan `admin.html`.

### 5. Upload ke GitHub Pages
1. Buat repository baru di GitHub (misal: `pmr`)
2. Upload `index.html` dan `admin.html` ke repository
3. Aktifkan GitHub Pages:
   - **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: `main`, Folder: `/ (root)`
   - **Save**
4. Tunggu 1-2 menit, akses:
   - Halaman siswa: `https://<username>.github.io/pmr/index.html`
   - Halaman admin: `https://<username>.github.io/pmr/admin.html`

Logo aplikasi otomatis ter-load dari:
```
https://yanuar-moga.github.io/pmr/assets/logo.png
```
Pastikan file `assets/logo.png` ada di repo GitHub Anda.

### 6. Ganti PIN Admin Default (PENTING!)
1. Buka halaman admin di GitHub Pages
2. Login dengan PIN default: **333**
3. Masuk ke menu **Konfigurasi**
4. Ganti **PIN Admin** dengan PIN baru yang aman (minimal 3 karakter)
5. Catat PIN admin baik-baik

### 7. Sync Ulang Daftar Anggota (jika perlu)
Setiap kali ada:
- Penambahan siswa baru di sheet JUMBARA
- Perubahan NISN siswa
- Siswa baru yang sebelumnya tidak punya NISN, sekarang sudah diisi NISN-nya

Lakukan **sync ulang**:
1. Buka halaman admin → menu **Konfigurasi**
2. Klik tombol **"Sync Daftar Anggota Sekarang"**
3. Daftar NISN terdaftar akan diperbarui dari sheet JUMBARA

Atau bisa juga dari spreadsheet:
- Buka spreadsheet → menu **JUMBARA PMR** (di top bar) → **Sync Daftar Anggota dari JUMBARA**

**Catatan**: Sync juga otomatis terjadi saat:
- Spreadsheet dibuka (trigger `onOpen`)
- Setiap kali siswa/admin mengupdate data siswa (auto-sync di backend)

---

## Penggunaan untuk Siswa

1. Buka link halaman siswa (`index.html`) di HP
2. Masukkan **NISN** Anda
3. Klik **Masuk**
4. Jika NISN terdaftar → data Anda tampil dalam mode read-only
5. Jika NISN tidak terdaftar → hubungi pembina PMR untuk didaftarkan
6. Klik tombol **"Edit Data"** (biru) → semua field menjadi bisa diubah
7. Perbaiki data yang salah: nama, kelas, alamat, no HP, data ortu, dll
8. Klik **"Update Data"** (hijau) untuk menyimpan
9. Selesai. **Tidak ada fitur cetak surat** di halaman siswa — untuk surat izin, minta ke pembina/admin.

---

## Penggunaan untuk Admin

1. Buka halaman admin (`admin.html`)
2. Login dengan PIN admin (default: 333)
3. **Dashboard**: lihat statistik & 5 siswa terbaru
4. **Data Siswa**:
   - Search by nama/NISN/kelas
   - Filter by kelas / jenis kelamin
   - Klik **Edit** untuk membuka drawer detail
   - Edit data → klik **Update** → tersimpan
   - Klik **Unduh Surat Izin** untuk generate PDF
5. **Konfigurasi**:
   - Lihat daftar anggota terdaftar (nama + NISN sebagai PIN)
   - Klik **Sync Daftar Anggota** untuk refresh daftar dari JUMBARA
   - Ganti PIN admin

### Menu "Cetak Surat Izin" (di sidebar admin)
1. Klik menu **"Cetak Surat Izin"** di sidebar
2. Tabel daftar semua siswa muncul, dengan tombol **"Cetak Surat"** (merah) per baris
3. Gunakan search/filter untuk mencari siswa tertentu
4. **Cetak per siswa**: klik tombol **"Cetak Surat"** pada baris siswa → PDF 1 halaman terdownload
5. **Cetak rekap total**: klik tombol **"Cetak Rekap Total (N)"** di toolbar atas → PDF multi-halaman berisi semua surat siswa terdownload
6. Jika data siswa belum lengkap, ada tanda ⚠ di tombol — surat tetap bisa dicetak (field kosong jadi `..........`)
7. Nama file PDF:
   - Per siswa: `Surat_Izin_JUMBARA_<NamaSiswa>.pdf`
   - Rekap total: `Rekap_Surat_Izin_JUMBARA_<N>siswa.pdf`

---

## Keamanan Data

- Siswa hanya bisa **mengubah datanya sendiri** (NISN target harus = NISN login)
- Admin bisa mengubah data siapa saja (dengan PIN admin)
- PIN admin disimpan di sheet `CONFIG!B1`
- Daftar NISN terdaftar disimpan di sheet `CONFIG!B4:B` (auto-sync dari JUMBARA)
- HTML di GitHub Pages tidak menyimpan PIN apa pun
- Cetak surat izin HANYA bisa dilakukan oleh admin

**Rekomendasi keamanan:**
- Ganti PIN admin default (`333`) segera setelah setup
- Jangan share PIN admin ke siswa
- Hanya siswa dengan NISN valid yang bisa login (sync daftar secara berkala)

---

## Struktur Data Sheet `JUMBARA`

Header baris 1 (kolom A-R):

| Kolom | Header | Field Key |
|---|---|---|
| A | NO | no |
| B | NAMA LENGKAP | nama_lengkap |
| C | NISN | nisn |
| D | JENIS KELAMIN | jenis_kelamin |
| E | KELAS | kelas |
| F | TEMPAT TGL LAHIR | tempat_tgl_lahir |
| G | AGAMA | agama |
| H | GOLONGAN DARAH | golongan_darah |
| I | HOBI | hobi |
| J | ALAMAT | alamat |
| K | Riwayat Penyakit/Alergi | riwayat_penyakit |
| L | NO HP ANAK | no_hp_anak |
| M | NAMA ORANG TUA | nama_ortu |
| N | TEMPAT, TGL LAHIR ORANG TUA | tempat_tgl_lahir_ortu |
| O | PEKERJAAN | pekerjaan |
| P | ALAMAT ORANG TUA | alamat_ortu |
| Q | NO HP ORTU | no_hp_ortu |
| R | FOTO | foto (URL) |

**Penting**: Siswa tanpa NISN (NISN kosong / `*`) **tidak akan terdaftar** sebagai anggota dan tidak bisa login. Admin harus mengisi NISN-nya dulu di sheet JUMBARA, lalu sync daftar anggota.

---

## Struktur Sheet `CONFIG` (auto-generated)

|   | A | B |
|---|---|---|
| **1** | ADMIN_PIN | `333` (default, ganti setelah login) |
| **2** | (kosong) | (kosong) |
| **3** | **NAMA** | **NISN** |
| **4** | Nama siswa 1 | NISN siswa 1 (= PIN login siswa 1) |
| **5** | Nama siswa 2 | NISN siswa 2 (= PIN login siswa 2) |
| ... | ... | ... |

---

## Menu Custom di Spreadsheet (Auto-add)

Setelah `Kode.gs` dipasang, saat spreadsheet dibuka akan muncul menu **"JUMBARA PMR"** di top bar:
1. **Setup CONFIG Sheet** - inisialisasi awal (buat CONFIG, set admin pin 333, sync anggota)
2. **Sync Daftar Anggota dari JUMBARA** - refresh daftar NISN dari sheet JUMBARA
3. **Cek Status CONFIG** - lihat status PIN admin & jumlah anggota

---

## Isi Surat Izin (Auto-generated, admin only)

Surat berisi data berikut (mengikuti template `SURAT IJIN ORANG TUA JUMBARA.docx`):

**Data Orang Tua/Wali** (diambil dari data siswa):
- Nama Lengkap → `nama_ortu`
- Tempat, Tanggal Lahir → `tempat_tgl_lahir_ortu`
- Pekerjaan → `pekerjaan`
- Alamat Rumah → `alamat_ortu`
- Nomor Telepon / HP (WA) → `no_hp_ortu`

**Data Siswa**:
- Nama Lengkap Siswa → `nama_lengkap`
- Tempat, Tanggal Lahir → `tempat_tgl_lahir`
- Kelas / Jurusan → `kelas` (default "IX" jika kosong)
- Asal Sekolah → SMP Negeri 1 Moga (hardcoded)
- Tingkatan PMR → Madya (hardcoded)
- Riwayat Penyakit / Alergi → `riwayat_penyakit`

**Data Kegiatan** (hardcoded):
- Nama Kegiatan: JUMBARA PMR XII PMI KABUPATEN PEMALANG TAHUN 2026
- Hari / Tanggal: Jumat-Minggu, 18-20 Desember 2026
- Tempat: PTPN IX Semugih, Kec. Moga, Kab. Pemalang
- Penyelenggara: PMI Kabupaten Pemalang
- Tanggal Surat: Pemalang, 28 November 2026

---

## Troubleshooting

### Siswa tidak bisa login ("NISN tidak terdaftar")
- Cek sheet `CONFIG` apakah NISN siswa ada di kolom B (mulai row 4)
- Jika belum, minta admin klik **Sync Daftar Anggota** di halaman admin
- Atau dari spreadsheet: menu **JUMBARA PMR → Sync Daftar Anggota dari JUMBARA**
- Pastikan NISN di sheet JUMBARA tidak kosong / `*`

### Admin tidak bisa login
- Pastikan PIN admin di `CONFIG!B1` benar (default: 333)
- Jika lupa PIN admin, jalankan fungsi `setupConfigSheet` di Apps Script editor (TIDAK akan overwrite PIN yang sudah ada, hanya isi jika kosong)
- Atau edit langsung cell `CONFIG!B1` di spreadsheet

### Error: "Gagal terhubung"
- Pastikan URL di variabel `GAS_URL` sudah benar dan diakhiri `/exec`
- Pastikan deployment tipe **Web app** dengan akses **Anyone**
- Coba redeploy: Deploy → Manage deployments → Edit → New version → Deploy

### Data siswa tidak muncul di admin
- Pastikan header baris 1 di sheet `JUMBARA` sesuai (lihat tabel di atas)
- Pastikan NISN di kolom C benar (text, bukan number)
- Klik tombol **Refresh** di halaman admin

### Surat PDF tidak terdownload
- Pastikan login sebagai admin (bukan siswa)
- Pastikan data siswa cukup lengkap (minimal nama_lengkap)
- Untuk data ortu yang kosong, akan muncul titik-titik `..........` di surat
- Cek browser, pastikan tidak memblokir download otomatis

### Mau ganti detail kegiatan (tanggal, tempat, dll)
- Edit variabel `SURAT_CONFIG` di bagian atas `Kode.gs`
- Save, lalu **deploy ulang** (Deploy → Manage deployments → Edit → Version: New version → Deploy)

---

## Maintenance

### Update Kode GAS
1. Edit `Kode.gs` di Apps Script editor
2. **Deploy ulang** dengan version baru (Deploy → New deployment → atau Manage deployments → Edit → New version)
3. URL tetap sama, tidak perlu update HTML

### Update HTML
- Edit langsung di GitHub, commit, GitHub Pages akan auto-update dalam 1-2 menit

### Backup Data
- Spreadsheet sudah otomatis tersimpan di Google Drive
- Bisa di-export ke xlsx kapan saja via File → Download

---

## Kontak

Aplikasi ini dibuat untuk PMR Madya SMP Negeri 1 Moga. Untuk pertanyaan teknis, periksa kembali README ini dan bagian Troubleshooting.
