## 🛡️ Vault Notes Pro

**Vault Notes Pro** adalah aplikasi manajemen catatan berbasis web yang dirancang untuk privasi mutlak. Menggunakan enkripsi **AES-256** untuk memastikan data Anda tetap aman di dalam penyimpanan lokal browser Anda.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Security](https://img.shields.io/badge/security-AES--256-orange.svg)

## ✨ Fitur Utama

- 🔐 **Enkripsi AES-256:** Data dienkripsi menggunakan PIN pribadi sebelum disimpan ke LocalStorage.
- 📂 **Ekspor Multi-Format:** Simpan catatan Anda ke format **PDF**, **Word (.doc)**, atau **Plain Text (.txt)**.
- 🌓 **Mode Gelap/Terang:** UI profesional yang ramah mata (Eye-care design).
- 🚫 **Zero Server:** Data tidak pernah meninggalkan perangkat Anda. Tidak ada database luar, tidak ada pelacakan.
- 📱 **Responsif:** Nyaman digunakan di desktop maupun smartphone.
- 🚀 **Instalasi Mudah:** Siap dideploy ke GitHub Pages hanya dalam hitungan detik.

## 🛠️ Teknologi yang Digunakan

- **Frontend:** HTML5, CSS3 (Custom Properties), JavaScript (Vanilla ES6).
- **Icons:** [Lucide Icons](https://lucide.dev/).
- **Fonts:** [Inter Font Family](https://fonts.google.com/specimen/Inter).
- **Encryption:** [CryptoJS](https://cryptojs.gitbook.io/docs/).
- **PDF Generation:** [jsPDF](https://github.com/parallax/jsPDF).

## 🔑 Keamanan
- PIN minimal terdiri dari 4-6 digit.
- PIN berfungsi sebagai *encryption key*. Jika Anda lupa PIN, data tidak dapat didekripsi karena alasan keamanan.
- Setiap browser/perangkat memiliki penyimpanan yang berbeda (Isolated Storage).
