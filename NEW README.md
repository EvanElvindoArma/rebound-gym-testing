# Analisis dan Testing Sistem Manajemen Membership Rebound Gym Jambi

Repository ini menyimpan dokumen, bukti, evaluasi kualitas, laporan kesiapan rilis, hasil pengujian regresi, dan catatan pengujian untuk proyek mata kuliah **Testing dan Implementasi Sistem** (Kelas 5E), Program Studi Sistem Informasi, Fakultas Sains dan Teknologi, UIN Sulthan Thaha Saifuddin Jambi, tahun 2026.

**Kelompok:** Kelompok 5

Proyek ini menguji dan mengevaluasi aplikasi web **Rebound Gym Jambi** (`rebound_gym`, basis data `rebound_gym_jambi`) berbasis PHP native, HTML5/CSS3 (Bootstrap 5), dan MySQL—mencakup pengujian bertingkat (Unit `UT-01` s.d. `UT-05`, Integration `IT-01` s.d. `IT-05`, System Black-Box 15 test case: 5 positive, 5 negative, 5 edge case, serta UAT `UAT-01` s.d. `UAT-04`), evaluasi ISO/IEC 25010 & target SMART (`SM-01` s.d. `SM-05`), kesiapan implementasi (*Conditional Go*), metrik kualitas & analisis akar masalah, *regression testing*, hingga Laporan Akhir Terintegrasi.

## Anggota Tim

| Nama | NIM | Peran |
|---|---|---|
| Adrian Aditia | 701240145 | Koordinator / Leader & Test Lead |
| Rifa Nadliaul Jannah | 701240136 | Test Planner / QA |
| Ella Elvira | 701240155 | Tester |
| Evan Elvindo Arma | 701240143 | Developer / Fix Owner |
| Bel Kalinton | 701240146 | Reviewer / Fasilitator UAT |
| Echa Ramanda | 701240130 | Documentation / Quality Analyst |

## Struktur Repository

```text
rebound-gym-testing/
├── 00_Project_Charter/
├── 01_Test_Plan/
├── 02_Test_Cases/
├── 03_Quality_Evaluation/
├── 04_Execution_Evidence/
├── 05_Defect_Log/
├── 06_Test_Report/
├── 07_Implementation/
├── 08_RTTM/
├── TESTING_BACKLOG.md
├── REPOSITORY_GUID.md
└── README.md
```

| Folder / Berkas | Isi | PIC |
|---|---|---|
| [00_Project_Charter](00_Project_Charter/) | Project charter dan revisinya | Koordinator / Leader |
| [01_Test_Plan](01_Test_Plan/) | Test plan dan versinya | Test Planner / QA |
| [02_Test_Cases](02_Test_Cases/) | Lembar skenario 15 test case, unit test, integration test, dan UAT | Test Planner / QA & Tester |
| [03_Quality_Evaluation](03_Quality_Evaluation/) | Evaluasi kualitas ISO/IEC 25010, target SMART (`SM-01` s.d. `SM-05`), dan metrik kualitas | Quality Analyst & Documentation |
| [04_Execution_Evidence](04_Execution_Evidence/) | Screenshot hasil eksekusi (`EV-01` s.d. `EV-15`) dan bukti pengujian/retest | Tester |
| [05_Defect_Log](05_Defect_Log/) | Defect log (`DEF-001` s.d. `DEF-004`), status penyelesaian, dan bukti tiap defect | Tester & Quality Analyst |
| [06_Test_Report](06_Test_Report/) | Laporan hasil analisis, pengujian, regression testing, dan laporan akhir terintegrasi | Documentation & Test Lead |
| [07_Implementation](07_Implementation/) | Arsip aplikasi `rebound_gym`, catatan setup lingkungan, dan kesiapan go-live | Developer / Fix Owner |
| [08_RTTM](08_RTTM/) | Matriks ketertelusuran kebutuhan/pengujian dan rantai bukti | Test Planner / QA & Documentation |
| `TESTING_BACKLOG.md` | Daftar pekerjaan, owner, prioritas, dan status | Koordinator / Leader |
| `REPOSITORY_GUID.md` | Aturan penamaan, versioning, dan alur kerja | Documentation |
| `README.md` | Ringkasan proyek, daftar anggota & peran, struktur folder, serta panduan penelusuran bukti | Koordinator / Documentation |

## Cara Menelusuri Bukti & Dokumen Utama

- **Baseline Pengujian & Retest (Pertemuan 9 / CP-1):** Skenario `UT-01`–`UT-05`, `IT-01`–`IT-05`, 15 test case sistem (`TC-P-01` s.d. `TC-E-05`), `UAT-01`–`UAT-04`, defect `DEF-001` s.d. `DEF-004` (100% tertutup pada retest 27/11/2026), serta tangkapan layar `EV-01` s.d. `EV-15`.
- **Evaluasi Kualitas & Target SMART (Pertemuan 10):** Penilaian 8 karakteristik ISO/IEC 25010 dan target `SM-01` s.d. `SM-05`.
- **Kesiapan Implementasi & Go-Live (Pertemuan 11):** Keputusan **Conditional Go**, strategi konversi, rencana *rollback*, dan *go-live checklist*.
- **Metrik Kualitas & Rekomendasi (Pertemuan 12):** Evaluasi metrik, dashboard RAG, analisis *5 Whys*, dan rekomendasi prioritas.
- **Regression Testing & Quality Evidence (Pertemuan 13):** Analisis dampak, hasil *retest* & *regression*, rantai keterlacakan bukti, dan perbandingan metrik sebelum–sesudah perbaikan.
- **Laporan Akhir Terintegrasi:** Dokumen komprehensif penyatuan seluruh tahapan, evaluasi, rekomendasi, *lessons learned*, dan lampiran bukti (`EV-01` s.d. `EV-15`).

## Aturan Singkat

- **Penamaan dokumen:** `NAMA_DOKUMEN_vX.Y[_status]`, misalnya `TEST_PLAN_v0.2_review`.
- **Versi:** v0.1 DRAFT, v0.2 REVIEW, v0.3 REVISED, v1.0 APPROVED. Versi final disetujui Koordinator / Leader.
- **Bukti:** `TC-E-01_YYYYMMDD_owner.png` / `EV-01` s.d. `EV-15` untuk bukti eksekusi dan `DEF-001_YYYYMMDD.png` untuk defect.
- **Defect:** Dicatat lebih dulu di Defect Log, lalu dikomunikasikan ke Developer / Fix Owner dengan menyebut ID defect, ID test case, dan nama file bukti.
- **Pembaruan:** Setiap perubahan di repository ditulis pada pesan commit yang menyebut dokumen dan perubahannya.

## Alur Kerja

Plan (Test Planner / QA) → Assign (Koordinator) → Execute (Tester) → Log (Tester) → Review (Reviewer) → Update (Documentation).