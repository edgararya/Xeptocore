# AGENTS.md

Aturan kerja untuk AI agent di repo **Xeptocore**. Baca file ini dulu sebelum mengubah apa pun.

## Wajib dibaca sebelum mulai

1. `docs/CONTEXT.md` untuk produk, latar belakang, stack, dan batasan.
2. `docs/design/technical-design.md` untuk arsitektur, keputusan teknis, dan utang teknis; serta `docs/specs/api-contract.md` untuk kontrak REST dan WebSocket.
3. Untuk pekerjaan UI/UX: `docs/design/flow-diagram.md` (alur dan layar) dan `docs/design/design-system.md` (token desain, komponen, aksesibilitas).

Folder `docs/adr/` dan `docs/tickets/` adalah struktur cadangan mengikuti template; belum ada isinya.

## Struktur repo

- `backend/` — FastAPI (Python). `app/main.py` REST + WebSocket, `app/detector.py` ensemble empat model, `app/face_utils.py` deteksi dan crop wajah, `app/scoring.py` skor ELA dan blur, `app/history.py` penyimpanan history, `app/live_session.py` agregasi sesi live scan, `app/schemas.py` model respons. Entry point: `server_entry.py` (executable PyInstaller) dan `run.py` (development). `weights/` dan `data/` git-ignored.
- `frontend/` — Electron + React. `src/main/` berisi proses utama, preload, IPC, live scan/tray, dan `pythonBridge.js`; `src/renderer/` berisi UI (`App.jsx`, `components/`, `hooks/`, `utils/`).
- `docs/` — dokumentasi.
- `testing/` — aset uji (video).
- `build_windows.bat` — membangun installer Windows.

## Aturan kerja

- Kerjakan satu tujuan atau perubahan per sesi. Jangan ubah file di luar lingkup; kalau perlu, catat dan tanya dulu.
- Jangan menambah dependensi baru (`backend/requirements.txt` atau `frontend/package.json`) tanpa menyebut alasannya dan menunggu persetujuan.
- Kontrak API REST/WebSocket dan bentuk `error_code` ada di `docs/specs/api-contract.md`. Jangan mengubah field JSON, pesan, atau perilaku WebSocket tanpa memperbarui spec-nya.
- Logika berat — inferensi model, deteksi/crop wajah, skor ELA/blur, agregasi `LiveSession`, dan history — ada di backend Python. Frontend hanya menampilkan hasil, menjembatani IPC lewat `window.api` (preload), dan mengambil tangkapan layar. Renderer tidak boleh mengimpor `electron` langsung; `contextIsolation: true`, `nodeIntegration: false`.
- Satu entri history untuk setiap upload, dan satu entri ringkasan untuk setiap sesi live scan — jangan menulis setiap frame ke history.
- Backend adalah layanan lokal tanpa autentikasi dengan CORS terbuka. Pertahankan bind `127.0.0.1` untuk build packaged; jangan ekspos port ke jaringan atau mengubah kebijakan CORS tanpa diskusi terpisah. Tidak ada secret cloud atau API key yang boleh di-hardcode.
- Kalau instruksi ambigu, tanya dulu. Jangan menebak.

## Gaya kode

- Python: `snake_case` dengan type hints, modul di `backend/app/`. Pesan error backend saat ini berbahasa Indonesia; nama variabel, fungsi, dan kelas dalam Bahasa Inggris. Ikuti pola yang sudah ada (`HistoryStore` dengan lock, `_run_analysis` dengan `_ANALYSIS_LOCK`).
- JS/JSX: CommonJS untuk `src/main/` (proses utama Electron), ESM/React untuk `src/renderer/`. Akses kemampuan native lewat `window.api`/preload, bukan `ipcRenderer` langsung di renderer. Ikuti pemisahan `components/`, `hooks/`, dan `utils/` yang sudah ada.
- Commit kecil dengan pesan jelas mengikuti Conventional Commits, misalnya `feat(backend): add POST /detect`, `fix(frontend): ...`, `docs: ...`, `refactor: ...`.

## Kualitas kode

- Jangan gabungkan perubahan perilaku dan perapian dalam satu langkah atau commit. Rapikan hanya yang berada dalam lingkup; untuk sisanya, usulkan refactor terpisah.
- Validasi semua data dari luar di perbatasan: file upload (ekstensi, MIME, sniff isi, ukuran), frame WebSocket (base64, decode, gambar), argumen IPC, dan isi `history.json` yang dibaca.
- Jangan menambah abstraksi untuk kebutuhan yang belum ada; pakai ulang util dan pola yang sudah ada.
- Tes backend: `pytest` dari folder `backend/` (butuh `pytest`, `numpy`, `opencv` — lihat `requirements-test.txt`; tes tidak memuat TensorFlow atau bobot model). Frontend: `npm run build:renderer` dari `frontend/`. Untuk perubahan docs/AGENTS, cek link relatif dan konsistensi dengan kode.

## Selesai berarti

1. Perubahan memenuhi tujuan dan pengecekan yang relevan sudah dijalankan (`pytest` untuk backend, build renderer untuk frontend, cek link untuk docs).
2. Jika kontrak API/WS berubah, `docs/specs/api-contract.md` diperbarui; jika arsitektur, keputusan, atau status kemampuan berubah, `docs/CONTEXT.md` atau `docs/design/technical-design.md` ikut diperbarui.
3. Ringkas apa yang diubah, file apa saja, dan cara mengujinya.
