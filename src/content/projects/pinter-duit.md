---
title: "Pinter Duit"
slug: "pinter-duit"
description: "Purwarupa asisten keuangan pribadi berbasis AI: mendeteksi langganan berulang, memperkirakan PPh 21, dan merangkum pengeluaran bulanan langsung dari browser."
category: "Web Application / FinTech"
tags: ["Laravel", "Livewire", "PHP", "TailwindCSS", "Google Gemini", "Pest"]
year: 2026
status: "prototype"
featured: false
thumbnail: "/images/projects/pinter-duit.svg"
liveUrl: ""
repoUrl: "https://github.com/AgungDwiSahputra/pinter-duit"
outcomes:
  - "Langganan berulang terdeteksi dari riwayat transaksi, dengan rekomendasi pertahankan atau hentikan dari AI"
  - "Estimasi PPh 21 tahunan dan bulanan dihitung dari penghasilan bruto dan status PTKP"
  - "Raport keuangan bulanan dapat diunduh sebagai gambar PNG"
---

## Overview

**Pinter Duit** adalah asisten keuangan pribadi berbasis web. Gagasannya adalah membantu masyarakat Indonesia memahami pengeluaran tanpa pencatatan manual, langsung dari browser tanpa memasang aplikasi *native*. Tampilannya dirancang *mobile-first*.

Proyek ini masih berupa **purwarupa**. Analisis langganan, kalkulator pajak, perhitungan dana menganggur, dan raport bulanan sudah ada di dalam kode. Layanan sinkronisasi rekening masih diarahkan ke lingkungan *sandbox* penyedia Open Finance, dan pengiriman pesan pengingat ke WhatsApp belum tersambung.

## Tech Stack

- **Backend:** Laravel 13 (PHP 8.3+), Laravel Queue
- **Frontend:** Livewire, Blade, TailwindCSS
- **Authentication:** Laravel Jetstream dan Sanctum
- **AI Model:** Google Gemini API
- **Testing:** Pest

## Key Features

- **Subscription Scanner:** Mencari transaksi dengan deskripsi sama yang muncul di minimal dua bulan berbeda, lalu meminta rekomendasi dari Gemini.
- **PPh 21 Calculator:** Estimasi pajak dengan tarif progresif dan pilihan status PTKP. Hasilnya berupa perkiraan.
- **Idle Money Card:** Menghitung selisih saldo dengan rata-rata pengeluaran bulanan, lalu menampilkan tautan ke platform investasi.
- **Monthly Report:** Ringkasan pemasukan, pengeluaran, kategori terbesar, dan julukan ringan sesuai pola belanja.
- **AI Spending Reminder:** Menyusun pesan pengingat dari pengeluaran mingguan. Pesannya baru dicatat di log aplikasi.
