# 🚀 Premium Student Bio - Management System

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/PHP_PDO-777BB4?style=for-the-badge&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Premium_UI-Gold?style=for-the-badge&logo=visual-studio-code&logoColor=white" />
</p>

---

### 🌟 Ultra Overview
Aplikasi **Biodata Siswa Elite** yang dirancang dengan arsitektur modern. Menghubungkan antarmuka mobile yang responsif (Flutter) dengan sistem backend yang aman dan efisien (PHP PDO).

---

## 📸 Visual Showcase

| 📱 Dashboard Utama | 📝 Smart Form | 🔍 Detail Eksklusif |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/1b2f025e-fc7f-4d41-a988-abe148f146a9" width="220" /> | <img src="https://github.com/user-attachments/assets/fe98aae9-eb4b-4c08-8ad0-a41dd5f9c711" width="220" /> | <img src="https://github.com/user-attachments/assets/749fb59e-06fd-4b5d-be47-27150593776e" width="220" /> |
| *Modern Grid List* | *Validation Ready* | *Deep Information* |

---

## 💎 Fitur Unggulan (Premium Edition)
* **✨ Animated UI**: Transisi halaman yang halus dan interaktif.
* **🛠️ Robust Backend**: Menggunakan PHP PDO untuk proteksi maksimal terhadap SQL Injection.
* **⚡ High Performance**: Load data cepat dengan efisiensi query MySQL.
* **🎨 Custom Theming**: Palet warna yang nyaman di mata dengan desain premium.

---

## 🛠️ Panduan Instalasi Cepat

### 1. 🗄️ Backend Setup (XAMPP)
1. Pindahkan folder `backend_php` ke direktori `htdocs`.
2. Eksekusi script database berikut di phpMyAdmin:
```sql
CREATE TABLE `siswa` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `nis` varchar(16) NOT NULL,
  `nama` varchar(50) NOT NULL,
  `tplahir` varchar(50) NOT NULL,
  `tglahir` date NOT NULL,
  `kelamin` varchar(15) NOT NULL,
  `agama` varchar(15) NOT NULL,
  `alamat` varchar(200) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
