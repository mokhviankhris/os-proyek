# Praktikum Sistem Operasi: Container dan LLM

**Nama:** Mokhammad Vian Kharis
**NIM:** 260203011
**Mata kuliah:** Sistem Operasi

Repositori ini berisi hasil praktikum tentang isolasi (namespace) dan pembatasan sumber daya (cgroups) pada container Docker, serta pengukuran model bahasa kecil (`qwen2.5:0.5b`) yang berjalan di dalam container Ollama.

## Isi repositori

| Berkas | Keterangan |
|---|---|
| `Dockerfile` | Image `so-sibuk` untuk uji batas CPU dan memori |
| `sibuk.py` | Program beban kerja (hitungan 5 detik, lalu memori naik 10 MB per langkah) |
| `ukur.py` | Alat ukur kecepatan, page fault, context switch, dan memori model |
| `hasil.csv` | Hasil pengukuran (ditambahkan tiap kali `ukur.py` dijalankan) |
| `spesifikasi.txt` | Spesifikasi komputer uji |

## Spesifikasi komputer uji

- CPU: AMD Ryzen 5 8645HS w/ Radeon 760M Graphics
- Thread (`nproc`): 12
- RAM: 15 GiB (swap 4 GiB) di WSL2
- Docker: 29.10.2, build 57d3ebd

## Cara menjalankan

```bash
docker build -t so-sibuk .
docker run --rm --cpus=1 so-sibuk
docker run --rm --cpus=0.5 so-sibuk
docker run --name so-sibuk --cpus=1 --memory=128m --memory-swap=128m so-sibuk

docker run -d --name so-ollama -p 127.0.0.1:11434:11434 -v so-ollama:/root/.ollama ollama/ollama:0.40.22
docker exec so-ollama ollama pull qwen2.5:0.5b
python3 ukur.py --label dasar
```

## Ringkasan hasil

| Percobaan | Hasil |
|---|---|
| `--cpus=1` | 48.110.460 hitungan dalam 5 detik |
| `--cpus=0.5` | 23.182.781 (sekitar 48%) |
| `--cpus=0.25` | 11.825.149 (sekitar 25%) |
| `--memory=128m` | berhenti di 120 MB, `exit=137`, `OOM=true` |
| Muat hangat | 0,78 detik, `pgmajfault` 0 |
| Muat dingin | 1,04 detik, `pgmajfault` 26 |

## Catatan

- `hasil.csv` berisi dua rangkaian `dasar` dan `muat-hangat` karena percobaan diulang untuk dokumentasi. Analisis memakai rangkaian kedua (bersama `muat-dingin`).
- Percobaan pertama `--cpus=0.5` menghasilkan 21.015.339, kemungkinan karena laptop sedang sibuk, lalu diulang.
- Muat dingin hanya satu ulangan.
