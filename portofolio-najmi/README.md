# Portofolio Najmi Azalia

Situs portofolio satu halaman untuk lamaran kerja di bidang **QC Microbiology, analis laboratorium, dan QA/QC** — dibangun sebagai HTML statis tanpa framework, tanpa server, dan tanpa database.

**Isi:** profil, ringkasan bukti, keahlian laboratorium, pengalaman, riset skripsi, publikasi, penghargaan, sertifikasi mutu (termasuk 5 pratinjau sertifikat), organisasi, dan kontak. Tersedia mode terang/gelap, tata letak responsif, serta tombol unduh CV.

## Struktur

```text
.
├── index.html                  # halaman utama (satu-satunya halaman)
├── .nojekyll                   # agar GitHub Pages tidak memproses dengan Jekyll
├── README.md
└── assets/
    ├── najmi.jpg               # foto profil 4:5
    ├── CV_Najmi_Azalia_Ubaedilah.pdf
    └── sertifikat/
        ├── iso-17025.jpg
        ├── gmp.jpg
        ├── iso-45001.jpg
        ├── iso-31000.jpg
        └── microbid.jpg
```

Semua tautan bersifat relatif, jadi situs tetap berfungsi baik di `https://username.github.io/` maupun `https://username.github.io/portofolio-najmi/`.

## Menerbitkan dengan GitHub Pages

1. Buat repository baru di GitHub, misalnya **`portofolio-najmi`** (public).
2. Unggah **isi folder ini** ke root repository — `index.html` harus berada di root, bukan di dalam subfolder.
   - Lewat web: **Add file → Upload files**, tarik `index.html`, `.nojekyll`, `README.md`, dan folder `assets`.
   - Lewat terminal:
     ```bash
     git init
     git add .
     git commit -m "Portfolio site"
     git branch -M main
     git remote add origin https://github.com/USERNAME/portofolio-najmi.git
     git push -u origin main
     ```
3. Buka **Settings → Pages**.
4. Di **Build and deployment**, pilih **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, lalu **Save**.
5. Tunggu 1–2 menit. URL akan muncul di halaman yang sama:
   `https://USERNAME.github.io/portofolio-najmi/`

Jika ingin alamat utama `https://USERNAME.github.io/`, nama repository harus persis **`USERNAME.github.io`**.

## Memperbarui isi

- **CV:** ganti `assets/CV_Najmi_Azalia_Ubaedilah.pdf` dengan versi terbaru (nama file dipertahankan agar tombol tetap bekerja).
- **Foto:** ganti `assets/najmi.jpg` dengan rasio 4:5 (mis. 1360×1700 px).
- **Sertifikat:** ganti gambar di `assets/sertifikat/` atau sunting kartunya di `index.html`.
- **Teks dan bagian:** sunting langsung `index.html`; semua CSS dan JavaScript ada di dalam file itu.

Setelah mengubah, commit dan push. GitHub Pages akan memperbarui otomatis dalam 1–2 menit.

## Catatan privasi

- Situs menampilkan email dan nomor telepon. Hapus baris telepon di bagian kontak bila tidak ingin dipublikasikan.
- Lima pratinjau sertifikat dipilih karena relevan dengan QC/QA. NIP pejabat penerbit pada sertifikat BSN sudah ditutup; tidak ada NIM, NIK, alamat, atau nomor telepon di pratinjau.
- Sertifikat TOEFA dan piagam Juara 1 tidak ditampilkan sebagai gambar karena memuat NIM/foto pribadi dan nama anggota tim lain.
- Jangan mengunggah KTP, NPWP, transkrip, atau dokumen pribadi lain ke repository publik.

## Kredit

© 2026 Najmi Azalia Ubaedilah. Isi dan foto milik pemilik repository. Silakan gunakan sebagai referensi tampilan, bukan sebagai template yang menyalin identitas.
