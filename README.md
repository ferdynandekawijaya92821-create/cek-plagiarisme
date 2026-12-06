# CekTeks: cek plagiarisme & deteksi AI (v4.13.0)

CekTeks adalah situs dan aplikasi untuk memeriksa **kesamaan naskah** (plagiarisme) dan **kemungkinan tulisan AI**
pada skripsi, jurnal, dan tugas berbahasa Indonesia atau Inggris. Hasilnya berupa laporan PDF ber-QR.

**Situs:** https://ferdynandekawijaya92821-create.github.io/cek-plagiarisme/

CekTeks tidak berafiliasi dengan Turnitin. Skor kesamaan dan skor AI adalah alat bantu, bukan bukti.

## Fitur utama

- **Mode pemeriksaan**:
  - *Umum*: untuk artikel, tulisan pribadi, dan dokumen kerja. Semua teks dihitung dan tampilannya ringkas.
  - *Akademik*: daftar pustaka/References dan kutipan langsung tidak dihitung, dan ada cek sitasi.
  - Filter keduanya tetap bisa diubah manual.
- **Cek plagiarisme**:
  - mencocokkan naskah dengan sumber internet (Wikipedia, OpenAlex, Crossref, DOAJ, dan lainnya), bank naskah, serta
    sumber yang diunggah sendiri;
  - mengenali parafrase;
  - filter daftar pustaka, kutipan, dan kecocokan kecil.
- **Deteksi tulisan AI** dengan analisis statistik gaya tulisan, lengkap dengan peta per bagian naskah.
- **Analisis model AI**:
  - *Kemiripan makna di perangkat*: model `paraphrase-multilingual-MiniLM-L12-v2` menemukan parafrase dan terjemahan.
    Unduhannya sekitar 130 MB dan hanya dimulai setelah pengguna menyalakan sakelar persetujuan, disertai bilah
    persentase. Setelah itu model jalan offline.
    Semua kalimat diperiksa bertahap, termasuk gabungan 2 kalimat berurutan. Hasilnya bertingkat (parafrase kuat /
    potensi parafrase) dengan slider sensitivitas, dan ada pilihan model MiniLM (bawaan) atau E5.
  - *Gaya tulisan oleh Claude (online, opsional)*: lewat fungsi server Supabase. Kunci API hanya ada di server.
- **Akun**:
  - login Google atau email (Supabase, kata sandi bcrypt, Row Level Security), atau akun offline terenkripsi;
  - riwayat pemeriksaan bersifat pribadi per akun.
- **Laporan** PDF, Word, dan TXT; perbandingan berdampingan; cek sitasi dan daftar pustaka; cek kode program;
  periksa banyak dokumen sekaligus.
- **Kuota & kode akses**: setiap perangkat mendapat 1 pemeriksaan gratis. Naskah berikutnya terkunci sampai pengunjung
  memasukkan kode akses yang dibuat pemilik setelah pembayaran QRIS. Kode ditandatangani dengan kunci pemilik.
  Fitur besar (banyak dokumen, bandingkan dokumen, kode program) khusus pemilik atau lewat pesanan.
- **Layanan berbayar**: daftar harga, pesanan, dan pembayaran QRIS dengan nominal otomatis.

## Cara memakai

1. Tekan **Buat akun gratis** di Beranda (atau **Masuk**). Menu utama baru tampil setelah masuk.
2. Belum pernah mencoba? Tekan **Coba contoh teks** untuk melihat salinan persis, parafrase, dan terjemahan dikenali.
3. Pilih **Mode pemeriksaan**: Umum atau Akademik.
4. Tempel teks, atau seret dan pilih berkas (PDF, Word, ODT, PPTX, RTF, HTML, TXT). Berkas dibaca di browser dan
   tidak diunggah ke server. Skor langsung muncul, dan kalimat yang ditandai diberi label *Sama persis*,
   *Kemiripan makna / parafrase*, atau *Terjemahan*. Ketuk sorotan untuk melihat penjelasannya.
5. Tekan **Cek di internet** untuk membandingkan dengan sumber daring.
6. Opsional, di kartu **Analisis model AI**:
   - nyalakan **Izinkan unduhan model AI**, lalu tekan **Jalankan model** untuk mencari parafrase atau terjemahan;
   - tekan **Analisis dengan Claude** bila fitur itu sudah dipasang.
7. Tekan **Unduh laporan PDF**.

## Cara memasang dan menjalankan

| Cara | Keterangan |
|---|---|
| Situs web | Folder `docs/` diterbitkan otomatis ke GitHub Pages oleh `.github/workflows/pages.yml` setiap ada perubahan di `main`. |
| Pasang di HP/laptop | Buka situsnya, lalu pilih *Pasang aplikasi* atau *Tambahkan ke layar utama*. Setelah dibuka sekali, situs jalan offline. |
| Aplikasi Android & desktop | Khusus pemilik: dibangun oleh `.github/workflows/apps.yml` sebagai artefak Actions (1 hari), tidak dirilis publik. |
| File mandiri | `cekteks/dist/CekTeks.html` berisi seluruh aplikasi dalam satu file dan bisa dibuka langsung di browser. |
| Server lokal | Jalankan `python3 -m http.server 8080 -d docs`, lalu buka `http://localhost:8080`. |

Panduan domain sendiri (`cekplagiarismeteks.id`) dan cara akses online/offline ada di
[`cekteks/HOSTING.md`](cekteks/HOSTING.md).

## Pengaturan pemilik situs

Pengaturan yang terlihat semua pengunjung disimpan di [`cekteks/web/site.json`](cekteks/web/site.json): kontak CS,
harga layanan, QRIS, iklan, login, dan domain. Ubah lewat editor GitHub, lalu Commit. Situs diperbarui otomatis
dalam 1–2 menit. Formulir pengaturan juga ada di situs, di `…/#pemilik`.

- Login online dan analisis Claude: [`cekteks/supabase/PANDUAN.md`](cekteks/supabase/PANDUAN.md). Model Claude diatur
  lewat rahasia `ANTHROPIC_MODEL` dan `ANTHROPIC_FALLBACK_MODEL`.
- Jembatan teks lengkap (Cloudflare Worker): [`cekteks/jembatan/README.md`](cekteks/jembatan/README.md).

## Pengembangan

```bash
python3 cekteks/web/build.py                     # bangun docs/ dan cekteks/dist/ dari cekteks/web/src/app.html
cd cekteks/web && npm install && npm test        # uji browser (Playwright + axe); ONLY="nama uji" untuk satu uji
bash cekteks/supabase/uji.sh                     # uji Row Level Security di PostgreSQL sementara
cd cekteks/supabase && npm ci && npm test        # uji fungsi server analisis-ai (tanpa panggilan API berbayar)
node cekteks/jembatan/test.mjs                   # uji jembatan
python3 -m pytest -q cekteks/tests               # uji mesin Python
```

Semua uji di atas dijalankan otomatis di CI (`.github/workflows/ci.yml`) untuk setiap pull request. Riwayat
perubahan ada di [`cekteks/CHANGELOG.md`](cekteks/CHANGELOG.md).

## Struktur

```
cekteks/web/        kode sumber situs (src/app.html), build.py, site.json, uji browser
cekteks/supabase/   skema basis data, uji RLS, fungsi server analisis-ai
cekteks/jembatan/   Cloudflare Worker untuk mengambil teks lengkap sumber
cekteks/app/        pembungkus aplikasi Android (Capacitor) dan desktop (Electron)
cekteks/dist/       file mandiri CekTeks.html (hasil build)
docs/               situs GitHub Pages (hasil build)
archive/kalori-cli/ proyek lama Kalori CLI Manager (tidak dipakai CekTeks)
```

## Hak cipta

© 2026 CekTeks. Seluruh hak dilindungi undang-undang, lihat [`LICENSE`](LICENSE). Pustaka pihak ketiga tercantum di
[`cekteks/web/VENDOR.md`](cekteks/web/VENDOR.md).
