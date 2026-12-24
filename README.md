# Klasifikasi Peran Taktis Pemain Sepak Bola pada Jaringan Operan (Passing Network) FIFA World Cup 2022 Menggunakan Graph Neural Network

Repositori ini berisi kode program, proposal, laporan kemajuan, dan laporan final untuk Proyek Ujian Akhir Semester (UAS) mata kuliah **Graf Sains Data**, Program Studi S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya (Kelas 2024B).

## Anggota Kelompok 10
* Siti Noerhalizah (24031554073)
* Stella Dagatha (24031554080)
* Haidee Salwa Widianto (24031554207)
* Na’illah Shania Rizqillah (24031554225)

## Ringkasan Proyek
Penelitian ini memodelkan 64 pertandingan FIFA World Cup 2022 dari **StatsBomb Open Data** ke dalam struktur graf berarah (*directed passing network*). Tugas yang diselesaikan adalah **Node Classification** untuk memprediksi 4 peran taktis pemain (*Goalkeeper*, *Defender*, *Midfielder*, dan *Forward*) menggunakan skema *inductive learning*.

* **Total Graf:** 64 pertandingan (45 *train*, 9 *validation*, 10 *test*)
* **Total Simpul (Nodes):** 1.978 pemain aktif
* **Total Busur (Edges):** 15.206 interaksi operan sukses antar-pemain
* **Fitur Simpul (11 fitur):** 7 fitur aktivitas individu & 4 fitur sentralitas topologi jaringan
* **Fitur Busur (3 fitur):** `pass_count`, `pass_accuracy`, dan `avg_pass_length`

## Hasil Evaluasi (Test Set - 310 Simpul)
| Model | Test Accuracy | Macro F1-Score | Macro Precision | Macro Recall |
| :--- | :---: | :---: | :---: | :---: |
| **GraphSAGE (Baseline)** | 69,35% | 0,7509 | 0,7569 | 0,7583 |
| **Edge-Conditioned GATv2 (Utama)** | **81,29%** | **0,8471** | **0,8481** | **0,8484** |

## Struktur Repositori
* `Kode_GNN_Kelompok10_GSD.ipynb` — Notebook utama berisi proses akuisisi data, *data wrangling*, ENA, pemodelan (GATv2 & GraphSAGE), serta evaluasi.
* `competitions.json` — File metadata daftar kompetisi dari StatsBomb Open Data.
* `Proposal_Kelompok_10_GSD.pdf` — Dokumen proposal awal proyek.
* `Laporan Kemajuan_Proyek GSD_Kelompok 10.pdf` — Dokumen laporan progres pengerjaan.
* `Laporan Final_Proyek GSD_Kelompok 10.pdf` — Dokumen laporan akhir proyek.

## Cara Menjalankan Kode
1. Buka file `Kode_GNN_Kelompok10_GSD.ipynb` menggunakan **Google Colab** (disarankan, dengan runtime GPU/CPU) atau **Jupyter Notebook**.
2. Pastikan pustaka yang dibutuhkan sudah terinstal dengan menjalankan perintah berikut pada sel pertama (atau di terminal):
   ```bash
   pip install statsbombpy torch torch-geometric networkx scikit-learn pandas numpy matplotlib seaborn
