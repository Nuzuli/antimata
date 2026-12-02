# antimata

Alat pertahanan privasi: cek indikasi stalkerware di Android, audit izin aplikasi, bersihkan metadata foto dan dokumen, plus daftar periksa keamanan.

![Demo](demo.gif)

antimata adalah kumpulan alat baris perintah (CLI) berbahasa Indonesia untuk membantu kamu memeriksa apakah ponselmu sedang dipantau, dan membersihkan jejak yang tanpa sadar kamu bagikan lewat foto dan dokumen. Semua pemeriksaan berjalan **100% lokal** di komputermu — tidak ada data yang dikirim ke mana pun.

## Fitur

- **`antimata paket`** — cocokkan daftar paket Android dengan indikator stalkerware (memakai berkas IOC dari proyek [stalkerware-indicators](https://github.com/AssoEchap/stalkerware-indicators)), plus deteksi nama paket mencurigakan.
- **`antimata izin`** — audit izin aplikasi dari keluaran `dumpsys` atau JSON: tandai izin berbahaya (lokasi, mikrofon, SMS, aksesibilitas, dan lainnya) per tingkat risiko.
- **`antimata metadata`** — periksa metadata tersembunyi di foto dan dokumen Office (merek/model kamera, waktu, GPS, penulis dokumen), lalu buat salinan bersihnya. Berkas asli tidak diubah.
- **`antimata checklist`** — daftar periksa keamanan praktis (akun, ponsel, dan lainnya) yang bisa disimpan sebagai Markdown.

## Instalasi

```bash
pip install antimata
```

Untuk pemeriksaan metadata **foto** (JPEG/PNG), pasang juga ekstra gambarnya:

```bash
pip install "antimata[gambar]"
```

Tanpa ekstra itu, fitur `paket`, `izin`, `checklist`, dan metadata dokumen Office tetap jalan — antimata tidak punya dependensi wajib sama sekali.

Butuh Python 3.9 atau lebih baru.

## Cara pakai

### 1. Cek indikasi stalkerware

Di ponsel Android, aktifkan USB debugging lalu ambil daftar paket:

```bash
adb shell pm list packages > paket.txt
```

Unduh `ioc.yaml` resmi dari [stalkerware-indicators](https://github.com/AssoEchap/stalkerware-indicators), lalu periksa:

```bash
antimata paket paket.txt --ioc ioc.yaml
```

Contoh keluaran:

```text
Paket diperiksa: 4 | indikator dimuat: 1
[TINGGI] com.contoh.pemantau: cocok indikator stalkerware: ContohPemantau
[RENDAH] com.contoh.phonespy: nama paket mengandung kata: spy (bisa salah alarm)
```

### 2. Audit izin aplikasi

```bash
adb shell dumpsys package packages > dumpsys.txt
antimata izin dumpsys.txt
```

Atau dari berkas JSON berbentuk `{"nama.paket": ["izin", ...]}`. Tambahkan `--json` bila hasil audit ingin diolah program lain.

### 3. Periksa & bersihkan metadata

```bash
antimata metadata periksa foto-liburan.jpg
antimata metadata bersih foto-liburan.jpg
```

Perintah kedua menulis `foto-liburan.bersih.jpg` di samping berkas asli — metadata seperti lokasi GPS, model kamera, dan waktu pengambilan sudah dibuang; berkas asli tidak disentuh.

### 4. Daftar periksa keamanan

```bash
antimata checklist              # tampilkan di terminal
antimata checklist --simpan checklist-keamanan.md
```

## Catatan penting

- Hasil pemeriksaan antimata adalah **indikator, bukan bukti**. Kecocokan nama/izin bisa salah alarm, dan "tidak ditemukan" **tidak** berarti ponselmu pasti aman — stalkerware yang canggih tidak tertangkap pemeriksaan sederhana ini.
- Bila kamu menemukan indikasi kuat dan merasa diawasi seseorang, utamakan keselamatanmu: jangan hapus aplikasi mencurigakan dari ponsel yang sama sebelum bicara dengan orang/lembaga yang kamu percaya, karena pelaku bisa menyadari dan keadaan bisa memburuk. Pertimbangkan menghubungi lembaga bantuan setempat.
- antimata tidak mengumpulkan, mengirim, atau menyimpan data apa pun di luar berkas yang kamu periksa sendiri.

## Lisensi

MIT — © Zainal Nuzuli
