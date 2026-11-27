# Aplikasi Data Siswa (Act9)

Aplikasi Android berbasis **Jetpack Compose** untuk menampilkan dan menambahkan data siswa yang terhubung dengan REST API menggunakan **Retrofit** dan **Kotlinx Serialization**.

## Fitur Utama
- **Daftar Siswa (`HomeScreen`)**: Menampilkan seluruh data siswa (nama, nomor telepon, dan alamat) dari server dengan penanganan *state* `Loading`, `Success`, dan `Error` (termasuk tombol *Retry*).
- **Tambah Data Siswa (`EntrySiswaScreen`)**: Formulir input data siswa baru lengkap dengan validasi input sebelum dikirim ke server melalui metode `POST`.

## Tampilan Aplikasi

| Halaman Utama (Daftar Siswa) | Halaman Tambah Data Siswa |
| :---: | :---: |
| <img width="250" alt="Halaman Utama" src="https://github.com/user-attachments/assets/aa0f0e75-81b9-4f25-8370-9617eea2658a" /> | <img width="250" alt="Halaman Tambah Siswa" src="https://github.com/user-attachments/assets/7cee0033-0f6f-4161-a572-ed2632555c3a" /> |

## Tech Stack & Arsitektur
- **Bahasa**: Kotlin
- **UI Toolkit**: Jetpack Compose & Material 3
- **Arsitektur**: MVVM (Model-View-ViewModel) dengan manual Dependency Injection (`ContainerApp`)
- **Networking**: Retrofit 2, OkHttp, & Kotlinx Serialization
- **Navigasi**: Jetpack Navigation Compose

## Struktur Package
```text
com.example.act9
├── apiservice        # Definisi endpoint REST API (GET & POST)
├── modeldata         # Data class model dengan anotasi @Serializable
├── repositori        # Abstraksi repository & konfigurasi container Retrofit
├── uicontroller
│   └── route         # Definisi rute & host navigasi Compose
└── view              # Komponen UI (HomeScreen, EntrySiswaScreen, TopAppBar) & ViewModel
