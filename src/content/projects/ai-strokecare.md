---
title: "AI StrokeCare"
slug: "ai-strokecare"
description: "Chatbot edukasi seputar stroke dan kesehatan umum berbasis Google Gemini. Memberi informasi awal, bukan diagnosis, dan bukan pengganti konsultasi dengan dokter."
category: "Web Application / Health Education"
tags: ["Node.js", "Express.js", "Google Gemini", "JavaScript", "HTML", "CSS", "Chatbot"]
year: 2026
status: "prototype"
featured: false
thumbnail: "/images/projects/ai-strokecare.svg"
liveUrl: ""
repoUrl: "https://github.com/AgungDwiSahputra/ai-strokecare"
outcomes:
  - "Tanya jawab edukasi stroke dalam bahasa Indonesia: pencegahan, penanganan awal, dan rehabilitasi"
  - "Model diinstruksikan untuk tidak memberi diagnosis dan mengarahkan pengguna ke tenaga medis"
  - "Model diinstruksikan mengarahkan gejala darurat ke layanan 119 atau UGD terdekat"
---

## Overview

**AI StrokeCare** adalah chatbot berbasis web untuk edukasi seputar penyakit stroke, mulai dari pencegahan, penanganan awal, hingga rehabilitasi. Chatbot ini juga menjawab pertanyaan umum tentang kesehatan manusia dan hewan peliharaan. Jawabannya dihasilkan oleh **Google Gemini** melalui server Node.js.

Aplikasi ini **bukan pengganti konsultasi medis profesional** dan tidak dibuat untuk mendiagnosis. Instruksi sistemnya membatasi topik pada kesehatan, melarang diagnosis definitif, dan meminta model mengarahkan pengguna ke dokter. Jawaban AI tetap bisa keliru. Bila muncul gejala darurat seperti wajah asimetris mendadak, kelemahan satu sisi tubuh, atau kesulitan bicara, segera hubungi 119 atau pergi ke UGD terdekat.

## Tech Stack

- **Backend:** Node.js, Express.js
- **AI Model:** Google Gemini (`gemini-2.5-flash`)
- **Frontend:** HTML, CSS, Vanilla JavaScript
- **File Upload:** Multer
- **Markdown:** marked.js

## Key Features

- **Stroke Education Chat:** Percakapan dalam bahasa Indonesia dengan fokus pada edukasi stroke.
- **Safety Instructions:** Aturan untuk model agar tidak mendiagnosis, hanya menjelaskan indikasi umum obat, dan mengingatkan pengguna mengikuti anjuran dokter.
- **Emergency Guidance:** Instruksi agar model mengarahkan pengguna ke 119 atau UGD bila ia menceritakan tanda-tanda stroke akut.
- **File Attachments:** Gambar, audio, dan dokumen hingga 10 MB dapat dilampirkan bersama pertanyaan.
- **Chat Interface:** Indikator mengetik, tampilan Markdown, dan status koneksi server.
