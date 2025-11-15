# 🔐 **Login, Sign Up, dan Forget Password – Java OOP + PostgreSQL + JPA**

Proyek ini mengimplementasikan fitur autentikasi pengguna berupa **Login**, **Sign Up**, dan **Forget Password** menggunakan **Java OOP**, **Java Swing**, **PostgreSQL**, dan **JPA (Java Persistence API)**.
Aplikasi ini dikembangkan untuk memenuhi tugas praktikum mata kuliah **Pemrograman Berbasis Objek**.

---

## 🌟 **Fitur Utama**

### ✅ **1. Login**

* ✔️ Validasi username & password
* ❌ Menolak login jika kredensial salah
* 🔁 Opsi *Forget Password?* untuk mengganti password

### 📝 **2. Sign Up**

* ➕ Menambahkan akun baru
* 🔒 Cek duplikasi username (primary key)
* 📢 Notifikasi berhasil/gagal

### 🔑 **3. Forget Password**

* 🔍 Mencari username terdaftar
* 🛠️ Menampilkan form ubah password jika username valid
* 🚫 Tidak mengizinkan perubahan jika username tidak ditemukan

---

## 🛠️ **Teknologi yang Digunakan**

* 🎨 **Java Swing** → Membuat GUI
* 🧩 **Java Persistence API (JPA)** → ORM untuk akses database
* 🐘 **PostgreSQL** → Penyimpanan data akun
* 🧱 **Object-Oriented Programming (OOP)** → Modular & efisien

---

## 🎨 **Desain Antarmuka**

Aplikasi menggunakan:

* 🏷️ Komponen Swing: `JLabel`, `JButton`, `JTextField`, `JPasswordField`
* ✒️ Font: **Century Gothic Bold**
* 🎨 Tema: **Cream** & **Mauve Pink** sebagai warna utama

---

## 🗄️ **Struktur Database**

### **🧾 Tabel: akun**

| Field    | Type       | Keterangan          |
| -------- | ---------- | ------------------- |
| username | varchar(*) | 🔑 Primary Key      |
| password | varchar(*) | 🔒 Disimpan via JPA |

📌 **Query pembuatan tabel:**

```sql
CREATE TABLE akun (
    username VARCHAR(50) PRIMARY KEY,
    password VARCHAR(50)
);
```

---

## 🔄 **Alur Sistem**

### 1️⃣ **Sign Up**

* User memasukkan data → sistem cek username
* ✔️ Jika unik → simpan ke database
* ❌ Jika sudah ada → gagal

### 2️⃣ **Login**

* User input kredensial
* 🟢 Jika cocok → masuk aplikasi
* 🔴 Jika salah → pesan error

### 3️⃣ **Forget Password**

* User memasukkan username
* 🔍 Sistem mencari di database
* 🟢 Jika ditemukan → tampilkan form ubah password
* 🔁 Password baru disimpan

---

## 🧩 **Kesimpulan**

Penerapan sistem autentikasi menggunakan **Java OOP**, **JPA**, dan **PostgreSQL** membuktikan bahwa:

* 🧱 Konsep OOP dapat menghasilkan kode yang terstruktur
* 🔗 JPA menyederhanakan proses manipulasi data tanpa query SQL manual
* 🐘 PostgreSQL menjadi penyimpanan data yang stabil
* 🔐 Kombinasi ketiganya menciptakan sistem autentikasi yang aman, modular, dan mudah dikembangkan

