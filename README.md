# 📚 Bookshelf Apps

<div align="center">

![Bookshelf Apps](https://img.shields.io/badge/Bookshelf-Apps-E93D6B?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**A modern and interactive web application for managing your personal book collection**

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Usage](#-usage) • [Technologies](#-technologies-used) • [Connect](#-connect-with-me)

</div>

---

## 📖 About

**Bookshelf Apps** adalah aplikasi web yang memungkinkan Anda untuk mengelola koleksi buku pribadi dengan cara yang modern dan interaktif. Aplikasi ini dilengkapi dengan fitur-fitur canggih seperti dark mode, animasi yang smooth, dan penyimpanan data lokal yang persisten.

Aplikasi ini dibangun dengan teknologi web modern dan dirancang dengan antarmuka yang user-friendly serta responsive di berbagai perangkat.

## ✨ Features

- 📖 **Manajemen Buku Lengkap**
  - Tambah buku baru dengan informasi lengkap (judul, penulis, tahun)
  - Tandai buku sebagai "Sudah Dibaca" atau "Belum Dibaca"
  - Hapus buku dari koleksi
  - Pindahkan buku antar kategori dengan mudah

- 💾 **Local Storage**
  - Data tersimpan secara otomatis di browser
  - Tidak perlu backend atau database
  - Data persisten meskipun browser ditutup

- 🌓 **Dark Mode**
  - Toggle antara mode terang dan gelap
  - Preferensi mode tersimpan otomatis
  - Transisi yang smooth dan nyaman di mata

- 🎨 **UI/UX Modern**
  - Animasi smooth menggunakan GSAP
  - Scroll reveal effects untuk pengalaman yang menarik
  - Image slider dengan Swiper.js
  - Typing animation untuk teks dinamis
  - Design responsive untuk semua ukuran layar

- 📊 **Real-time Counter**
  - Menampilkan jumlah total buku dalam koleksi
  - Update otomatis saat ada perubahan

## 🎯 Demo

Aplikasi ini dapat dijalankan langsung di browser Anda tanpa memerlukan instalasi atau konfigurasi tambahan. Cukup buka file `index.html` dan mulai kelola koleksi buku Anda!

## 🚀 Installation

### Prerequisites

- Web browser modern (Chrome, Firefox, Safari, Edge)
- Text editor (optional, jika ingin modifikasi)

### Quick Start

1. **Clone repository ini**
   ```bash
   git clone https://github.com/ketsar28/bookshelf-apps.git
   ```

2. **Masuk ke direktori project**
   ```bash
   cd bookshelf-apps
   ```

3. **Buka di browser**
   - Langsung buka file `index.html` di browser Anda
   - Atau gunakan Live Server di VS Code untuk development

## 💻 Usage

### Menambah Buku Baru

1. Klik tombol **"Tambahkan Buku"** (ikon +)
2. Isi form dengan informasi buku:
   - Judul Buku (maksimal 120 karakter)
   - Nama Penulis (maksimal 60 karakter)
   - Tahun Terbit
3. Klik **"Save"** untuk menyimpan

### Menandai Buku Sebagai Sudah Dibaca

- Klik tombol **"Read"** (ikon centang) pada buku di kolom "Belum Dibaca"
- Buku akan otomatis berpindah ke kolom "Sudah Dibaca"

### Mengembalikan Buku ke Belum Dibaca

- Klik tombol **"Unread"** (ikon undo) pada buku di kolom "Sudah Dibaca"
- Buku akan kembali ke kolom "Belum Dibaca"

### Menghapus Buku

- Klik tombol **"Delete"** (ikon tempat sampah) pada buku yang ingin dihapus
- Buku akan terhapus permanen dari koleksi

### Toggle Dark Mode

- Klik toggle switch di pojok kanan atas
- Preferensi mode akan tersimpan otomatis

## 📁 Project Structure

```
bookshelf-apps/
│
├── assets/
│   ├── img/              # Gambar dan ilustrasi
│   │   ├── bg2.jpg
│   │   ├── bg3.jpg
│   │   ├── bg6.jpg
│   │   ├── bg7.jpg
│   │   ├── bg10.jpg
│   │   ├── logo.png
│   │   ├── read1.jpg
│   │   ├── unread.jpg
│   │   ├── recycle-bin.png
│   │   └── wave.png
│   │
│   └── js/               # JavaScript files
│       ├── main.js       # Logic utama aplikasi
│       └── storage.js    # Manajemen localStorage
│
├── index.html            # Main HTML file
├── style.css             # Styling file
└── README.md             # Project documentation
```

## 🛠️ Technologies Used

### Core Technologies
- **HTML5** - Struktur semantic markup
- **CSS3** - Styling dengan custom properties dan animations
- **JavaScript (ES6+)** - Logic dan interactivity

### Libraries & Frameworks
- **[GSAP](https://greensock.com/gsap/)** - High-performance animations
- **[Swiper.js](https://swiperjs.com/)** - Modern mobile touch slider
- **[Typed.js](https://github.com/mattboldt/typed.js/)** - Typing animation library
- **[ScrollReveal](https://scrollrevealjs.org/)** - Scroll animations
- **[Ionicons](https://ionic.io/ionicons)** - Beautiful icon library
- **[Font Awesome](https://fontawesome.com/)** - Icon toolkit

### Storage
- **LocalStorage API** - Browser-based data persistence

## 🎨 Features Highlight

### Animation & Effects
- **GSAP Animations**: Smooth entrance animations untuk elemen UI
- **ScrollReveal**: Animasi reveal saat scroll untuk pengalaman yang engaging
- **Swiper Slider**: Background image carousel dengan autoplay
- **Typed.js**: Efek typing untuk welcome message dan copyright

### Responsive Design
- Optimized untuk desktop, tablet, dan mobile
- Flexible layout yang menyesuaikan dengan ukuran layar
- Touch-friendly interface untuk perangkat mobile

### User Experience
- Instant feedback untuk setiap aksi
- Smooth transitions dan animations
- Intuitive interface yang mudah dipahami
- Persistent data tanpa perlu login

## 🔧 Development

### Customize

Anda dapat dengan mudah mengkustomisasi aplikasi ini:

1. **Mengubah tema warna**: Edit CSS variables di `style.css`
2. **Menambah fitur**: Modifikasi `main.js` untuk logic tambahan
3. **Mengubah gambar**: Ganti file di folder `assets/img/`

### Local Development

Untuk development lokal, disarankan menggunakan local server seperti:

```bash
# Menggunakan Python
python -m http.server 8000

# Menggunakan Node.js
npx http-server

# Menggunakan PHP
php -S localhost:8000
```

## 📝 Browser Compatibility

| Browser | Supported Version |
|---------|-------------------|
| Chrome  | Latest ✅ |
| Firefox | Latest ✅ |
| Safari  | Latest ✅ |
| Edge    | Latest ✅ |
| Opera   | Latest ✅ |

## 🤝 Contributing

Kontribusi, issues, dan feature requests sangat diterima!

Jika Anda ingin berkontribusi:
1. Fork repository ini
2. Buat branch fitur Anda (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan Anda (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buka Pull Request

## 📸 Screenshots

> *Aplikasi ini menampilkan interface yang modern dan user-friendly dengan dukungan dark mode dan animasi yang smooth.*

## 🎓 Learning Resources

Project ini merupakan implementasi praktis dari:
- DOM Manipulation dengan JavaScript
- Web Storage API (LocalStorage)
- Event Handling
- Animation Libraries Integration
- Responsive Web Design
- Modern CSS Techniques

## 🐛 Known Issues

Saat ini tidak ada known issues. Jika Anda menemukan bug, silakan buat issue di repository.

## 🔮 Future Enhancements

Beberapa fitur yang direncanakan untuk versi mendatang:
- [ ] Search dan filter buku
- [ ] Export/Import data ke JSON
- [ ] Kategori/tag untuk buku
- [ ] Rating system
- [ ] Book cover upload
- [ ] Cloud sync dengan Firebase
- [ ] Progressive Web App (PWA) support

## 🌟 Connect With Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ketsar.aaw/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hello!)

**Muhammad Ketsar Ali Abi Wahid**

*Developer | Writer | Student*

</div>

---

## 📄 License & Copyright

<div align="center">

**Copyright © 2025 Muhammad Ketsar Ali Abi Wahid**

All rights reserved. This project is created and maintained by [Muhammad Ketsar Ali Abi Wahid](https://github.com/ketsar28/).

---

**Made with ❤️ by Muhammad Ketsar Ali Abi Wahid**

⭐ **If you find this project useful, please consider giving it a star!** ⭐

</div>
