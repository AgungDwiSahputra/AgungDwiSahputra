---
title: "Point-of-Sales"
slug: "point-of-sales"
description: "Aplikasi kasir offline-first untuk toko kecil: transaksi tetap tersimpan saat internet putus, lalu terkirim otomatis ke server ketika koneksi kembali."
category: "Web Application / Point of Sales"
tags: ["Astro", "Preact", "TypeScript", "TailwindCSS", "Supabase", "PostgreSQL", "Dexie.js", "PWA"]
year: 2026
status: "in development"
featured: false
thumbnail: "/images/projects/point-of-sales.svg"
liveUrl: ""
repoUrl: "https://github.com/AgungDwiSahputra/Point-of-Sales"
outcomes:
  - "Kasir tetap bisa mencatat transaksi tanpa internet; data disimpan di perangkat dan disinkronkan otomatis"
  - "Struk dicetak langsung dari browser ke printer thermal lewat Web Bluetooth"
  - "Katalog online per toko dengan pemesanan yang masuk ke daftar pesanan dan dapat diteruskan ke WhatsApp"
---

## Overview

Proyek ini adalah sistem kasir (*point of sale*) berbasis web untuk toko kecil. Aplikasinya dibangun dengan pendekatan **Jamstack**: halaman statis dari Astro, komponen interaktif dari Preact, dan Supabase sebagai database sekaligus autentikasi, tanpa server aplikasi yang harus dikelola sendiri.

Fokus utamanya adalah **offline-first**. Produk dan transaksi disimpan di browser memakai IndexedDB, sehingga kasir tetap bisa bekerja saat koneksi terputus. Transaksi yang belum terkirim masuk antrean dan dikirim ulang secara otomatis. Setiap transaksi memakai UUID yang dibuat di perangkat, dan stok dipotong oleh fungsi database. Bila stok ternyata tidak cukup, transaksi ditandai perlu ditinjau.

## Tech Stack

- **Frontend:** Astro, Preact, TypeScript, TailwindCSS
- **Database & Auth:** Supabase (PostgreSQL, Row Level Security, fungsi RPC)
- **Offline Storage:** Dexie.js (IndexedDB), PWA dengan service worker
- **Testing:** Vitest dan PGlite untuk uji migrasi serta aturan akses
- **CI/CD:** GitHub Actions yang menjalankan tes dan *type check* sebelum build

## Key Features

- **Offline-First Checkout:** Pencatatan penjualan tunai dan QRIS, lengkap dengan diskon, pajak, ongkir, biaya tambahan, dan hitungan kembalian.
- **Automatic Sync:** Antrean transaksi dengan percobaan ulang bertahap saat server tidak terjangkau.
- **Bluetooth Receipt Printing:** Cetak struk ke printer thermal pada browser yang mendukung Web Bluetooth.
- **Online Catalog & Orders:** Halaman katalog publik per toko, pemesanan oleh pembeli, dan pemantauan status pesanan. Harga dan total dihitung ulang di server.
- **Sales Reports:** Ringkasan penjualan, grafik, produk terlaris, riwayat transaksi, pembatalan transaksi, dan unduhan CSV.
- **Role-Based Access:** Peran pemilik dan kasir. Kasir bergabung lewat kode undangan, dan akses data antar-toko dibatasi dengan Row Level Security.
