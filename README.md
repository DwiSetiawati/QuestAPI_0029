# Aplikasi Data Siswa

Aplikasi Android berbasis **Jetpack Compose** untuk mengelola data siswa yang terhubung dengan REST API menggunakan **Retrofit** dan **Kotlinx Serialization**.

## Tech Stack & Arsitektur

- **Bahasa**: Kotlin
- **UI Toolkit**: Jetpack Compose & Material 3
- **Arsitektur**: MVVM (Model-View-ViewModel) dengan *manual Dependency Injection* (`ContainerApp`)
- **Networking**: Retrofit 2, OkHttp, & Kotlinx Serialization
- **Navigasi**: Jetpack Navigation Compose

---

# Act 9: Baca & Tambah Data

## Fitur Act 9

- **Daftar Siswa (`HomeScreen`)**: Menampilkan seluruh data siswa (nama, nomor telepon, dan alamat) dari server, dengan penanganan *state* `Loading`, `Success`, dan `Error` (termasuk tombol *Retry*).
- **Tambah Data Siswa (`EntrySiswaScreen`)**: Formulir input data siswa baru dengan validasi sebelum dikirim ke server melalui metode `POST`.

## Struktur Package Act 9

```text
com.example.act9
├── apiservice
│   └── ServiceApiSiswa.kt        # Definisi endpoint REST API (GET & POST)
├── modeldata
│   └── DataSiswa.kt              # Data class model dengan anotasi @Serializable
├── repositori
│   ├── ContainerApp.kt           # Konfigurasi Retrofit & Dependency Injection
│   └── RepositoryDataSiswa.kt    # Abstraksi & implementasi repository jaringan
├── ui.theme
│   ├── Color.kt
│   ├── Theme.kt
│   └── Type.kt
├── uicontroller
│   ├── route
│   │   ├── DestinasiEntry.kt
│   │   ├── DestinasiHome.kt
│   │   └── DestinasiNavigasi.kt
│   └── PetaNavigasi.kt           # Host navigasi & pengaturan rute Compose
├── view
│   ├── HalamanEntry.kt           # UI form tambah data siswa
│   ├── HalamanHome.kt            # UI halaman utama daftar siswa
│   └── SiswaTopAppBar.kt         # Komponen TopAppBar aplikasi
├── viewmodel
│   ├── EntryViewModel.kt         # Manajemen state & validasi form entry
│   ├── HomeViewModel.kt          # Manajemen state pemuatan data siswa
│   └── PenyediaViewModel.kt      # Factory inisialisasi ViewModel
└── MainActivity.kt               # Entry point utama aplikasi
```

## Tampilan Aplikasi Act 9

| Halaman Utama (Daftar Siswa) | Halaman Tambah Data Siswa | Hasil Penambahan Data |
| :---: | :---: | :---: |
| <img width="240" alt="Halaman Utama" src="https://github.com/user-attachments/assets/6ae9337d-83fd-4b35-9a27-2bcb9f72fb07" /> | <img width="240" alt="Halaman Tambah Siswa" src="https://github.com/user-attachments/assets/8de6e9e2-931b-440a-9d96-e5b331242547" /> | <img width="240" alt="Hasil Penambahan Data" src="https://github.com/user-attachments/assets/ae627a40-ac06-4142-a83f-a15827d1fd6b" /> |

---

# Act 10: Detail, Edit & Hapus Data

## Fitur Baru di Act 10

- **Detail Siswa (`DetailSiswaScreen`)**: Menampilkan data satu siswa berdasarkan `id` melalui metode `GET`.
- **Edit Data Siswa (`EditSiswaScreen`)**: Mengubah data siswa yang sudah ada melalui metode `PUT`.
- **Hapus Data Siswa**: Menghapus data siswa dengan dialog konfirmasi melalui metode `DELETE`.
- **Navigasi ke Detail**: Item siswa di halaman utama sekarang bisa diklik untuk membuka halaman detail.

## File yang Ditambahkan / Diubah di Act 10

```text
com.example.act9
├── apiservice
│   └── ServiceApiSiswa.kt        # (diubah) tambah endpoint GET by id, PUT, DELETE
├── repositori
│   └── RepositoryDataSiswa.kt    # (diubah) tambah getSatuSiswa, editSatuSiswa, hapusSatuSiswa
├── uicontroller
│   ├── route
│   │   ├── DestinasiDetail.kt    # (baru) rute halaman detail
│   │   └── DestinasiEdit.kt      # (baru) rute halaman edit
│   └── PetaNavigasi.kt           # (diubah) tambah rute detail & edit
├── view
│   ├── HalamanDetail.kt          # (baru) UI detail data siswa
│   ├── HalamanEdit.kt            # (baru) UI form edit data siswa
│   └── HalamanHome.kt            # (diubah) item siswa bisa diklik ke detail
└── viewmodel
    ├── DetailViewModel.kt        # (baru) state detail & hapus data siswa
    ├── EditViewModel.kt          # (baru) state & validasi form edit
    └── PenyediaViewModel.kt      # (diubah) tambah DetailViewModel & EditViewModel
```

## Tampilan Aplikasi Act 10

### Baca & Tambah Data

| Halaman Utama | Form Entry Kosong | Form Entry Terisi | Hasil Penambahan |
| :---: | :---: | :---: | :---: |
| <img width="200" alt="01_home_baca" src="https://github.com/user-attachments/assets/9c76c8f5-a5b1-470f-a8e6-9a4727c5a303" /> | <img width="200" alt="02_entry_kosong" src="https://github.com/user-attachments/assets/6e332af8-6ddc-410f-90d5-6f6f6046076e" /> | <img width="200" alt="03_entry_terisi" src="https://github.com/user-attachments/assets/91e1a006-6f43-4f84-866b-94a10066f5db" /> | <img width="200" alt="04_hasil_tambah" src="https://github.com/user-attachments/assets/b6435a81-6db0-4073-846c-ed890e29707a" /> |

### Detail & Edit Data

| Detail Siswa | Edit (Awal) | Edit (Diubah) |
| :---: | :---: | :---: |
| <img width="200" alt="05_detail" src="https://github.com/user-attachments/assets/73a95d0f-a47b-4d9d-a915-be0bcb5ef3db" /> | <img width="200" alt="06_edit_awal" src="https://github.com/user-attachments/assets/351ba156-4e8c-4854-b82c-fe40ee95ffd4" /> | <img width="200" alt="07_edit_diubah" src="https://github.com/user-attachments/assets/d0dca92a-7d8c-4918-9f6b-ac893a262daf" /> |

| Hasil Edit | Detail Setelah Edit |
| :---: | :---: |
| <img width="200" alt="08_hasil_edit" src="https://github.com/user-attachments/assets/0744c3fc-c219-4880-9ac5-ed8c205e21b8" /> | <img width="200" alt="09_detail_setelah_edit" src="https://github.com/user-attachments/assets/9b59517a-b521-45f9-8f2c-b7d4d298d75a" /> |

### Hapus Data

| Konfirmasi Hapus | Hasil Hapus |
| :---: | :---: |
| <img width="200" alt="10_konfirmasi_hapus" src="https://github.com/user-attachments/assets/a03cbc79-0eba-479a-bb2c-bcf9502986bd" /> | <img width="200" alt="11_hasil_hapus" src="https://github.com/user-attachments/assets/1f03ff72-38cc-49e8-9926-eb7f5eb40325" /> |
