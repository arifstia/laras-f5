# Laras F5-TTS Indonesia

Server **F5-TTS** fine-tune Bahasa Indonesia untuk aplikasi **LarasTTS**.
Aplikasi di HP tetap memakai mesin lokal; F5 dipakai kalau butuh kualitas
paling natural, lewat GPU.

## Isi repo

| Berkas | Keterangan |
|---|---|
| `Laras-F5-Colab.ipynb` | Server F5 di Colab GPU (gratis). Buka sekali klik di bawah. |
| `hf-space/` | Berkas untuk Space Hugging Face (ZeroGPU). Lihat `hf-space/CATATAN.txt`. |

## Jalankan di Colab (gratis, paling cepat)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arifstia/laras-f5/blob/main/Laras-F5-Colab.ipynb)

1. Buka tautan di atas → **Runtime → Change runtime type → T4 GPU**
2. Jalankan sel 1 → 2 → 3
3. Salin alamat `https://xxxxx.gradio.live` yang muncul di akhir sel 3
4. Buka aplikasi LarasTTS → **Pengaturan → F5 di GPU** → tempel alamat → **Simpan → Uji**

Sel 3 harus tetap berjalan selama server dipakai. Kalau Colab putus,
jalankan ulang dan tempel alamat baru (alamat berubah tiap sesi).

## Space Hugging Face (URL tetap)

Space sudah tersedia di
<https://huggingface.co/spaces/Arifsepsi10/laras-f5>.

ZeroGPU baru bisa dipakai kalau akun berumur ≥ 30 hari (atau langganan PRO).
Detail ada di `hf-space/CATATAN.txt`.

## Berkas yang tidak ikut di-commit

`ref12.wav` (540 KB, biner) — suara referensi server. Unduh dari Space:

<https://huggingface.co/spaces/Arifsepsi10/laras-f5/resolve/main/ref12.wav>

Notebook Colab mengunduhnya otomatis dari sana.

## Model & lisensi

- Model: `Eempostor/F5-TTS-INDO-FINETUNE-V2`
- Lisensi model: **CC-BY-NC-4.0** (non-komersial)
- Kode di repo ini: MIT
