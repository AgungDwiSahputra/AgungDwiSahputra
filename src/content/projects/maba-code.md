---
title: "MABA Code"
slug: "maba-code"
description: "Asisten coding agentik di terminal yang dibangun di atas Strands Agents dan Amazon Bedrock, dengan izin berlapis sebelum agen mengubah file atau menjalankan perintah."
category: "Developer Tools / AI Agent"
tags: ["Python", "Strands Agents", "Amazon Bedrock", "AWS", "MCP", "CLI", "AI Agent"]
year: 2026
status: "in development"
featured: false
thumbnail: "/images/projects/maba-code.svg"
liveUrl: ""
repoUrl: "https://github.com/AgungDwiSahputra/maba-code"
outcomes:
  - "Agen dapat membaca, mencari, dan mengedit kode serta menjalankan perintah langsung dari terminal"
  - "Setiap tindakan melewati aturan izin deny, ask, lalu allow yang ditegakkan oleh program, bukan oleh model"
  - "Kemampuan agen bisa diperluas lewat sub-agen, skills, hooks, dan server MCP"
---

## Overview

**MABA Code** adalah asisten coding yang bekerja di terminal. Pengguna menulis permintaan dalam bahasa sehari-hari, lalu agen membaca kode, mengusulkan perubahan, dan menjalankan perintah yang dibutuhkan. Alur kerjanya terinspirasi Claude Code, sedangkan mesinnya dibangun di atas **Strands Agents** dan model di **Amazon Bedrock**.

Perhatian utamanya adalah kendali pengguna. Sebelum menulis file atau menjalankan perintah yang berisiko, dialog izin menjelaskan apa yang diminta, menampilkan perubahannya, dan menyebutkan dampaknya. Pagar ini berbasis pola dan bukan *sandbox*, sehingga pembatasan izin di sisi AWS tetap disarankan. Versi saat ini adalah 0.3.0.

## Tech Stack

- **Language:** Python 3.10+
- **Agent Framework:** Strands Agents
- **Model Provider:** Amazon Bedrock melalui boto3
- **Terminal UI:** Rich dan prompt_toolkit
- **Extension:** Model Context Protocol (MCP)

## Key Features

- **Layered Permissions:** Mode standar, terima-edit, rencana, dan bypass, ditambah aturan izin yang bisa diatur sendiri. File rahasia seperti `.env` dan kunci privat diblokir di semua mode.
- **Transparent Terminal UI:** Baris status langkah kerja agen, pratinjau *diff*, dan ringkasan di akhir giliran.
- **Sub-Agents & Skills:** Tugas bisa dibagi ke sub-agen dengan konteks terpisah, dan prosedur berulang disimpan sebagai skill.
- **Hooks & MCP:** Perintah kustom pada titik tertentu dalam siklus agen, serta sambungan ke tool dari server MCP.
- **Session Management:** Percakapan tersimpan dan bisa dilanjutkan, konteks panjang diringkas, dan perubahan file terakhir bisa dibatalkan dengan `/undo`.
- **Background Tasks:** Perintah panjang berjalan di latar belakang, dan prompt dapat diulang berkala dengan `/loop`.
