# Browser Automation & Interactive Web Remote Desktop (HITL)

Panduan operasional dan arsitektur otomasi Instagram berbasis peramban (Puppeteer) yang dilengkapi jembatan remote desktop interaktif (noVNC) untuk intervensi manusia saat menghadapi puzzle verifikasi, CAPTCHA, atau 2FA.

---

## 1. Arsitektur Human-in-the-Loop (HITL)

Saat Meta Graph API token kadaluarsa atau akun terkena checkpoint keamanan, otomasi berbasis API terhenti. Alur browser mandiri memungkinkan penerbitan langsung melalui web Instagram, dengan jembatan GUI web untuk intervensi manual tanpa menghentikan server VPS:

```
[Agen / CLI / Cron]
       │
       ▼
[ig-browser-uploader.js (Puppeteer)] ── DISPLAY=:99 ──► [Xvfb :99]
                                                             │
                                                        [Fluxbox WM]
                                                             │
                                                        [x11vnc :5900]
                                                             │
                                                       [websockify :6080]
                                                             │
[Mas Bagas / Operator via Web Browser] ◄─── HTML5 noVNC ─────┘
 (http://<IP>:6080/vnc.html?autoconnect=true&resize=scale)
```

---

## 2. Layanan Jembatan Remote Desktop (Browser Gateway)

Layanan gateway terletak di `/home/ubuntu/browser-gateway/`:

- **Display Virtual**: Xvfb pada `:99` resolusi `1280x800x24`.
- **Window Manager**: `fluxbox` ringan tanpa compositing berat.
- **VNC Daemon**: `x11vnc` terikat pada `127.0.0.1:5900`.
- **Websocket / HTTP Proxy**: `websockify` pada `0.0.0.0:6080` menyajikan berkas statis `/usr/share/novnc` via flag `--web=/usr/share/novnc`.

### Perintah Operasional
```bash
# Menyalakan gateway (idempotent, cek proses sebelum launch)
/home/ubuntu/browser-gateway/start-gateway.sh

# Mematikan gateway
/home/ubuntu/browser-gateway/stop-gateway.sh

# Cek status port listener
ss -ltnp | grep -E ':(5900|6080)'
```

---

## 3. Skrip Penerbitan Browser (`ig-browser-uploader.js`)

Lokasi berkas aktif: `/home/ubuntu/penelitian-pola-pikir-ai/scripts/ig-browser-uploader.js`

### Fitur Utama:
1. **Stealth Flags & First-Run Bypass**:
   - Menghapus flag `navigator.webdriver`, mengonfigurasi viewport 1280x800, masking Chrome user-agent modern.
   - Wajib sertakan flag `--no-first-run --no-default-browser-check --disable-fre --password-store=basic` untuk mencegah Chromium menampilkan dialog modal Terms of Service (ToS) / First Run Experience yang memblokir halaman web.
2. **Fleksibilitas Sesi Cookie**:
   - Mendukung format array cookie standar Puppeteer/Chromium (`[{"name":"sessionid", ...}]`).
   - Mendukung format key-value sederhana: `{"sessionid": "...", "ds_user_id": "...", "csrftoken": "..."}`.
   - Sesi tersimpan di direktori profil atau file JSON: `/home/ubuntu/.browser-desktop/profile` atau file sesi terisolasi.
3. **Selektor Dwi-Bahasa (Bilingual DOM Matcher)**:
   - Tombol Buat: `aria-label="Postingan baru"`, `aria-label="New post"`, teks "Buat", atau "Create".
   - Tombol Selanjutnya: teks "Selanjutnya" atau "Next".
   - Tombol Bagikan: teks "Bagikan" atau "Share".
4. **Input Berkas Gambar**:
   - Menemukan input tersembunyi `input[type="file"][accept*="image"]` dan mengunggah multi-file carousel secara berurutan.

### Contoh Eksekusi CLI:
```bash
# Jalankan dry-run untuk verifikasi alur UI tanpa mempublikasikan
node /home/ubuntu/penelitian-pola-pikir-ai/scripts/ig-browser-uploader.js \
  --images /path/to/slide-1.png,/path/to/slide-2.png,/path/to/slide-3.png,/path/to/slide-4.png \
  --caption "Caption warta..." \
  --session /home/ubuntu/.chronicle-secrets/instagram-session.json \
  --dry-run

# Publikasi riil
node /home/ubuntu/penelitian-pola-pikir-ai/scripts/ig-browser-uploader.js \
  --images /path/to/slide-1.png,/path/to/slide-2.png,/path/to/slide-3.png,/path/to/slide-4.png \
  --caption "Caption warta..." \
  --session /home/ubuntu/.chronicle-secrets/instagram-session.json
```

---

## 4. Prosedur Intervensi Manusia (Solving CAPTCHA / Login)

Bila sesi belum login atau Instagram memicu checkpoint keamanan:

1. Nyalakan gateway: `/home/ubuntu/browser-gateway/start-gateway.sh`.
2. Buka browser: `http://<IP_SERVER>:6080/vnc.html?autoconnect=true&resize=scale`.
3. Luncurkan Chromium ke layar virtual:
   ```bash
   DISPLAY=:99 /usr/local/bin/chromium \
     --no-sandbox \
     --disable-dev-shm-usage \
     --no-first-run \
     --no-default-browser-check \
     --disable-fre \
     --password-store=basic \
     --user-data-dir=/home/ubuntu/.browser-desktop/profile \
     https://www.instagram.com/accounts/login/
   ```
4. Operator mengontrol peramban lewat noVNC (klik mouse, input password, verifikasi puzzle/OTP).
5. Setelah berhasil masuk ke beranda Instagram, profil otomatis menyimpan cookie sesi di `/home/ubuntu/.browser-desktop/profile`.
6. Skrip otomasi selanjutnya dapat berjalan kembali secara headless.

---

## 5. Kaidah & Jebakan (Pitfalls)

- **Wajib flag `--no-sandbox` dan `--disable-dev-shm-usage`**: Tanpa flag ini, Chromium di lingkungan container/VPS sering crash tiba-tiba karena alokasi shared memory `/dev/shm` yang terbatas.
- **Wajib flag `--no-first-run --no-default-browser-check --disable-fre`**: Jika profil baru digunakan tanpa flag ini, Chromium akan menampilkan dialog sambutan "Terms of Service" yang memblokir navigasi URL sampai tombol konfirmasi ditekan secara visual.
- **Tangkapan Layar Headless via `ffmpeg`**: Bila `scrot` atau `import` tidak terpasang di VPS minimalis, tangkap layar X11 menggunakan `ffmpeg -y -f x11grab -video_size 1280x800 -i :99.0 -vframes 1 /tmp/screenshot.png`.
- **Automasi Keyboard/Mouse Virtual dengan `xdotool`**: Untuk memfokuskan jendela atau menekan Enter pada dialog sistem X11 secara terprogram, gunakan `DISPLAY=:99 xdotool search --onlyvisible --class chromium windowactivate --sync key Return`.
- **Haram menyimpan password mentah di skrip atau git**: Kredensial akun Instagram harus dimasukkan manual oleh operator via noVNC saat pertama kali login; setelah itu hanya cookie sesi terenkripsi/terisolasi yang disimpan.
- **Toleransi transisi tombol dialog modal**: Instagram menggunakan animasi transisi CSS saat membuka modal unggah berkas; berikan jeda eksplisit (1.5 - 2 detik) setelah upload file sebelum mencari tombol "Selanjutnya" agar selektor tidak gagal mendeteksi node DOM.
