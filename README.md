# 🛡️ Network Log Insight Assistant

**Agen AI berbasis Langflow yang mengubah log jaringan mentah menjadi ringkasan kejanggalan, tingkat risiko, dan rekomendasi tindakan.**

![Langflow](https://img.shields.io/badge/Built%20with-Langflow-6C5CE7)
![LLM](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4)
![Input](https://img.shields.io/badge/Input-CSV-2ea44f)
![Status](https://img.shields.io/badge/Status-Capstone%20Project-orange)

> Capstone Project IBM x Hacktiv8: *Data with AI Agent* (Track 1: Langflow)

---

## 📌 Latar Belakang

Log jaringan mencatat semua aktivitas koneksi, login, dan error. Jumlahnya bisa ribuan baris per hari, sehingga sulit dibaca manual, apalagi oleh admin pemula. Akibatnya, kejanggalan seperti login gagal berulang atau lonjakan koneksi sering terlambat disadari.

**Network Log Insight Assistant** membantu admin jaringan pemula dan tim IT kecil memahami log mereka dengan cepat, tanpa perlu tool monitoring berbayar.

## ✨ Fitur Utama

- 📂 **Membaca log CSV** langsung dari file
- 🔍 **Mendeteksi kejanggalan** disertai bukti dari log (IP, jumlah kejadian, waktu)
- 🚦 **Menentukan tingkat risiko**: High, Medium, atau Low
- ✅ **Rekomendasi bertahap** berisi tindakan, alasan, dan cara verifikasi
- 🧑‍⚖️ **Human-in-the-loop**: keputusan sensitif (misalnya blokir IP) tetap di tangan admin
