```markdown
# E-Raport — Aplikasi Raport Digital untuk Sekolah

Deskripsi singkat
-----------------
E-Raport adalah rancangan aplikasi rapor digital untuk memudahkan proses penilaian, distribusi, dan pelaporan hasil belajar siswa. Aplikasi ini ditujukan untuk sekolah dasar/madrasah/menengah yang ingin menggantikan rapor manual dengan sistem online yang aman, mudah, dan mobile-friendly.

Visi
----
Menyediakan platform rapor digital yang:
- Mempercepat input dan pemrosesan nilai oleh guru.
- Menyediakan deskripsi otomatis untuk capaian kompetensi.
- Memberi akses terkontrol untuk wali kelas, orang tua, dan siswa.
- Memfasilitasi pencetakan massal dan distribusi online.

Fitur Utama (ringkas)
---------------------
- Manajemen data (siswa, guru, kelas, mapel).
- Input & pengolahan nilai: formatif, sumatif, sikap, ekstrakurikuler.
- Deskripsi nilai otomatis berbasis aturan atau template.
- Cetak rapor (PDF) massal dan per-siswa.
- Akses multi-level: Admin, Operator, Guru, Wali Kelas, Orang Tua, Siswa.
- Notifikasi distribusi (email / WhatsApp / SMS).
- Riwayat perubahan nilai & audit log.
- Integrasi (opsional): Dapodik/EMIS, Google Classroom, LMS.
- Mobile responsive / PWA untuk akses dari smartphone.

MVP (Minimum Viable Product)
----------------------------
1. Autentikasi dasar + role management (Admin, Guru, Wali Kelas, Orang Tua).
2. CRUD Siswa, Guru, Kelas, Mata Pelajaran.
3. Form input nilai harian dan ujian, simpan ke DB.
4. Generator deskripsi otomatis sederhana (template berbasis rentang nilai).
5. Lihat rapor per siswa dan export PDF.
6. Riwayat perubahan nilai.

Opsi Teknologi yang Direkomendasikan
------------------------------------
- Backend: Laravel (PHP) atau Django (Python) — cepat untuk CRUD, autentikasi, dan PDF generation.
- Frontend: React atau Vue untuk UI interaktif; atau blade/templating jika memilih Laravel fullstack.
- Database: MySQL / PostgreSQL.
- PDF: Dompdf / wkhtmltopdf (Laravel) atau WeasyPrint / xhtml2pdf (Django).
- Notifikasi: Integrasi email + gateway WhatsApp (mis. WA API) untuk pengumuman distribusi.
- Deployment: Server VPS / Cloud (DigitalOcean, GCP, AWS) + storage untuk backup.
- Opsional: PWA untuk akses offline ringan.

Struktur Proyek (saran)
-----------------------
- backend/         # Laravel atau Django app
- frontend/        # React / Vue app (jika dipisah)
- docs/            # Dokumen API, arsitektur, dan panduan pengguna
- scripts/         # Migration, seeders, docker-compose
- infra/           # Config deployment (Docker, k8s manifests, terraform)

Rencana Kerja & Milestone Awal
------------------------------
Milestone 1 (2-3 minggu):
- Setup repo + CI (lint, tests)
- Auth + role management
- CRUD entitas utama (siswa, guru, kelas, mapel)

Milestone 2 (3-4 minggu):
- Modul input nilai & deskripsi otomatis
- Export PDF rapor per siswa
- UI dasar untuk guru & wali kelas

Milestone 3 (2 minggu):
- Notifikasi distribusi
- Riwayat/audit log
- Pengujian integrasi & deploy ke staging

Keamanan & Privasi
------------------
- Enkripsi komunikasi (HTTPS).
- Hak akses berbasis role.
- Audit log untuk perubahan nilai.
- Backup rutin DB dan export data.

Panduan Kontribusi
------------------
- Gunakan branching model: feature/*, fix/*, chore/*.
- Tulis unit/integration tests untuk logic penilaian dan PDF generation.
- Lengkapi issue dengan langkah reproduksi dan acceptance criteria.

Referensi & Inspirasi
---------------------
- e-Rapor Kemendikbud
- Rapor Digital Madrasah (RDM)
- Integrasi Dapodik / EMIS

Kontak
------
Project maintainer: promptforaihub
```