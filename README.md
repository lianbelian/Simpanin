# Simpanin

**Your Personal Digital Vault.** Penyimpanan digital pribadi untuk menyimpan dan mengelola website/bookmark, file & dokumen, API key/token, password, environment variables, code snippet, catatan, license key, dan data penting lainnya.

**Web Installer & Live Preview:** https://simpanin-yanndev.netlify.app/  
**Pengembang:** **yanndev**

Simpanin berjalan **sepenuhnya di perangkat Anda**. Tidak ada server, database server, VPS, Firebase, Supabase, akun, atau layanan cloud. Tidak ada data dummy. Data baru tersimpan hanya setelah Anda menambahkannya sendiri.

## Fitur

- **Bento Dashboard & Kalender Aktivitas**: Ringkasan vault, grafik aktivitas 7 hari terakhir, dan **Kalender Aktivitas** interaktif untuk melihat item apa saja yang diunggah atau dibuat pada setiap tanggal.
- **3 Pilihan Tema**: **Dark Mode**, **Light Mode**, dan **Liquid Glass** (dapat diganti dari Sidebar, Topbar, atau Settings).
- **Navigasi Lengkap**: Dashboard, All Items, Links, Files & Documents, Developer Vault, Secrets, Notes & Snippets, Collections, Favorites, Archive, Trash, Settings.
- **Links**: Simpan URL/judul/deskripsi/tags/catatan, buka tab baru, salin URL, pencarian, filter, favorite, read later, tampilan grid/list.
- **Files & Documents**: Upload, download, preview yang didukung browser, rename, hapus, pencarian, tags, ukuran, tanggal, collection. File disimpan lokal (IndexedDB/OPFS), tidak diunggah ke mana pun.
- **Developer Vault**: API key/token/endpoint, environment variable, connection string, JSON config, code/SQL/command; sembunyikan/tampilkan nilai, salin, edit, hapus, pencarian.
- **Secrets & Credentials**: Username, password, token, license key, recovery code, catatan pribadi; **masked secara default**, master password, derivasi kunci PBKDF2 + enkripsi AES-GCM via Web Crypto, auto-lock, peringatan saat menyalin.
- **Notes & Snippets**: Teks, Markdown, code, SQL, JSON, terminal, catatan pribadi; autosave, pencarian, tags, collection, salin, pratinjau Markdown.
- **Collections & Tags**: Satu item dapat memiliki banyak tag dan satu collection.
- **Pencarian Global Lokal**: Judul, deskripsi, URL, tags, nama file, catatan, resource developer (`Ctrl+K`). **Nilai secret plaintext tidak diindeks.**
- **Backup & Restore Lokal**: Ekspor seluruh data (opsional terenkripsi `.json`), impor dengan validasi, konfirmasi sebelum menimpa, penanganan berkas rusak, restore mode gabung atau ganti semua.
- **Aplikasi Desktop Native (Electron) & Web Installer**: Dapat dijalankan sebagai aplikasi desktop mandiri tanpa membuka browser dan tanpa mengetik `npm run dev` secara manual.

## Instalasi & Cara Menjalankan

Butuh **Node.js 18+** (disarankan 20+).

### 1. Via Web Installer (Paling Mudah)
1. Buka **https://simpanin-yanndev.netlify.app/** dan klik **Install (.ZIP)** untuk mengunduh `Simpanin-Vault-v0.1.0.zip`.
2. Ekstrak folder ZIP tersebut.
3. Klik dua kali **`SETUP-INSTALL.bat`** — dependensi, runtime Electron, dan shortcut Desktop **Simpanin** akan disiapkan otomatis.
4. Selanjutnya cukup klik ikon **Simpanin** di Desktop untuk langsung membuka aplikasi!

### 2. Menjalankan Secara Manual (Developer)

```bash
cd SIMPANIN
npm install
```

- **Buka sebagai Aplikasi Desktop (Electron):**
  - Klik dua kali `Simpanin.vbs` (otomatis menjalankan `npm run dev` di background dan membuka jendela Electron), atau jalankan:
    ```bash
    npm run app
    ```
- **Mode Development Web:**
  ```bash
  npm run dev
  ```
  Buka alamat yang ditampilkan Vite (biasanya `http://localhost:5173`).
- **Build Produksi & Preview:**
  ```bash
  npm run build
  npm run preview
  ```
- **Buka Web Installer Lokal:**
  ```bash
  npm run installer
  ```
  Atau klik dua kali `Open-Web-Installer.bat` (`http://localhost:4175`).

## Backup dan Restore

1. Buka **Settings → Backup & Restore → Export backup**.
2. Isi **Password backup** untuk backup terenkripsi (disarankan), atau kosongkan untuk backup `.json` biasa. Password backup ini **terpisah** dari master password vault.
3. Simpan berkas `.json` yang diunduh di tempat aman milik Anda.
4. Untuk memulihkan, buka **Settings → Backup & Restore**, pilih berkas pada **File backup**, isi **Password backup** jika berkas terenkripsi, pilih mode **Gabungkan** atau **Ganti semua data**, lalu klik **Import**.

Panduan lengkap: `BACKUP-GUIDE.md`.

## Keamanan dan Batas

- Master password tidak disimpan plaintext; kunci enkripsi diturunkan saat runtime.
- Saat master password diganti, seluruh nilai terenkripsi dienkripsi ulang otomatis dengan password baru.
- Nilai secret ditampilkan tertutup secara default dan tidak dicatat ke console/log.
- Semua data berada lokal di perangkat ini. Gunakan fitur backup secara berkala.

## Struktur Proyek

```text
src/            komponen UI, halaman, hooks, lib (db, storage, crypto, backup, search)
public/         manifest, service worker, ikon SVG
electron/       main process aplikasi desktop Electron
launcher/       ikon .ico & skrip peluncur otomatis Windows
web-installer/  halaman web installer, live preview mockup laptop, & paket ZIP
```

## Catatan Teknis

- React + TypeScript + Vite + Electron.
- IndexedDB (Dexie) untuk data, IndexedDB/OPFS untuk file.
- Web Crypto API (PBKDF2 + AES-GCM) untuk enkripsi.
- Ikon: Lucide.

## Panduan Lain

- `INSTALL-GUIDE.md` — instalasi, development, build, dan instalasi PWA/offline.
- `BACKUP-GUIDE.md` — ekspor, impor, enkripsi backup, dan pemulihan.
- `USAGE-GUIDE.md` — pemakaian tiap menu, keyboard shortcut, dan tips.
- `DESIGN-NOTES.md` — catatan visual dari referensi desain.

---

Dikembangkan oleh **yanndev** · Aplikasi lokal satu pengguna tanpa akun, tanpa server, dan tanpa sinkronisasi cloud.
