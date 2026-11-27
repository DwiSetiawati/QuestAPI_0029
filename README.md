# Aplikasi Data Siswa (Act9)

Aplikasi Android berbasis **Jetpack Compose** untuk menampilkan dan menambahkan data siswa yang terhubung dengan REST API menggunakan **Retrofit** dan **Kotlinx Serialization**.

## Fitur Utama
- **Daftar Siswa (`HomeScreen`)**: Menampilkan seluruh data siswa (nama, nomor telepon, dan alamat) dari server dengan penanganan *state* `Loading`, `Success`, dan `Error` (termasuk tombol *Retry*).
- **Tambah Data Siswa (`EntrySiswaScreen`)**: Formulir input data siswa baru lengkap dengan validasi input sebelum dikirim ke server melalui metode `POST`.

## Tampilan Aplikasi

| Halaman Utama (Daftar Siswa) | Halaman Tambah Data Siswa | Hasil Penambahan Data |
| :---: | :---: | :---: |
| <img width="240" alt="Halaman Utama" src="https://github.com/user-attachments/assets/6ae9337d-83fd-4b35-9a27-2bcb9f72fb07" /> | <img width="240" alt="Halaman Tambah Siswa" src="https://github.com/user-attachments/assets/8de6e9e2-931b-440a-9d96-e5b331242547" /> | <img width="240" alt="Hasil Penambahan Data" src="https://github.com/user-attachments/assets/ae627a40-ac06-4142-a83f-a15827d1fd6b" /> |

## Tech Stack & Arsitektur
- **Bahasa**: Kotlin
- **UI Toolkit**: Jetpack Compose & Material 3
- **Arsitektur**: MVVM (Model-View-ViewModel) dengan manual Dependency Injection (`ContainerApp`)
- **Networking**: Retrofit 2, OkHttp, & Kotlinx Serialization
- **Navigasi**: Jetpack Navigation Compose

## Struktur Package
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
```[cite: 1]
