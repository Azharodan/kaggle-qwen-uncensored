# Panduan Kaggle — GPU Gratis buat Model AI Lokal

Tujuan: menjalankan model **Qwen3.5 9B Uncensored** (yang kemarin tidak muat di mesin Mbah) di GPU gratis Kaggle, dari notebook yang sudah Mbah siapkan: `kaggle-qwen-uncensored.ipynb`.

## Yang Le lakukan (sekali saja di awal)

1. Buka **kaggle.com** → **Sign In** (boleh pakai akun Google) atau **Register** kalau belum punya akun.
2. **Verifikasi nomor HP**: menu profil → **Settings** → bagian verifikasi nomor HP. Ini syarat Kaggle supaya GPU dan internet bisa dinyalakan.
3. Klik **Create → New Notebook**.
4. Di notebook baru: **File → Import Notebook → Upload** → pilih berkas `kaggle-qwen-uncensored.ipynb`.
5. Di panel kanan notebook, atur:
   - **Accelerator: GPU T4 x2**
   - **Internet: On**
6. Klik **Run All**. Urutannya otomatis: cek GPU → pasang Ollama → unduh model (±5,6 GB, ini yang paling lama) → tes jawab → sel terakhir adalah tempat ngobrol dengan modelnya (ketik `keluar` untuk berhenti).

## Yang perlu diingat

- Jatah GPU gratis: **±30 jam per minggu**, satu sesi maksimal **12 jam**. Selesai pakai, matikan sesi (**Run → End session**) supaya jatah tidak terbuang percuma.
- Berkas di dalam sesi **hilang saat sesi berakhir** — di sesi berikutnya model diunduh lagi dari awal (beberapa menit, otomatis dari notebook yang sama).
- Semua berjalan di sesi Kaggle milik Le; tidak ada data yang dikirim ke tempat lain.
- Kalau ada langkah yang macet atau muncul pesan error, kirim tangkapan layarnya ke Mbah — nanti Mbah bantu perbaiki notebook-nya.
