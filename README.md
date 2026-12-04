# sc-vpn-fixed — Fork Perbaikan

Fork dari **`alrescha79-cmd/sc-vpn`** (commit `c53d2ac`, lisensi MIT).
Dipakai dan dimodifikasi dengan izin pemilik. Ini **fork lengkap yang bisa
di-install langsung** — semua file teks diunduh dari repo ini saat install,
bukan lagi dari repo asli.

Repo asli: https://github.com/alrescha79-cmd/sc-vpn

## Cara install

Pastikan sudah berada di user `root`, lalu jalankan:

```bash
apt-get update && \
apt-get --reinstall --fix-missing install -y whois bzip2 gzip coreutils wget screen nscd build-essential && \
wget --inet4-only --no-check-certificate -O setup.sh https://raw.githubusercontent.com/roodyzain7/sc-vpn-fixed/main/setup.sh && \
chmod +x setup.sh && \
screen -S setup ./setup.sh
```

Hapus instalasi:

```bash
wget -O uninstaller.sh https://raw.githubusercontent.com/roodyzain7/sc-vpn-fixed/main/uninstall.sh && chmod +x uninstaller.sh && sudo ./uninstaller.sh
```

Lihat `install.md` / `uninstall.md` untuk panduan lengkap (sudah diarahkan ke
fork ini).

## Daftar perbaikan

### A1 — Marker `#` + nama protokol di template config xray diganti `//` + nama
- `VMess-VLESS-Trojan+Websocket+gRPC/vmess/config.json` (vmess, vmessgrpc)
- `VMess-VLESS-Trojan+Websocket+gRPC/vless/config.json` (vless, vlessgrpc)
- `VMess-VLESS-Trojan+Websocket+gRPC/trojan/config.json` (trojan, trojangrpc)
- `VMess-VLESS-Trojan+Websocket+gRPC/shadowsocks/config.json` (ssws, ssgrpc)
- Semua pola jangkar `sed` yang memakai marker tersebut ikut disesuaikan di 16
  file: `project/addvmess`, `addvless`, `addtrojan`, `addshadowsocks`,
  `addvmessjson.sh`, `renewaccvmess.sh`, `renewaccvless.sh`, `renewacctrojan.sh`,
  `renewshadowsocks.sh`, `trialvmess`, `trialvless`, `trialtrojan`,
  `trialshadowsocks`, `menuvmess`, `menuvless`, `menutrojan`
  (slash pada marker baru di-escape agar tetap cocok dengan baris marker
  di template).
- Baris komentar user (`### username tanggal`) di dalam config **tidak diubah**
  — format itu dipakai `grep "^### "` di script cek/hapus/perpanjang.

> **Catatan jujur:** setelah perbaikan ini, template config lolos parser JSON
> strict (setelah baris `//` dihapus) dan aman untuk semua versi xray.
> Saat pengecekan kami menemukan pembaca JSON Xray-core versi terbaru ternyata
> **sudah** men-strip komentar `#` juga (terverifikasi dari source
> `XTLS/Xray-core`, `infra/conf/json/reader.go`) — jadi perubahan marker ini
> adalah perbaikan ketahanan, bukan jaminan bahwa inilah satu-satunya penyebab
> di VPS kamu. Kepastian mana yang menimpa instalasi kamu tetap butuh log VPS
> (lihat "Yang belum terverifikasi" di bawah).

### A2 — `yha.pem` (sertifikat haproxy) tidak lagi kosong
- Sebelumnya `cat xray.crt xray.key > /etc/haproxy/yha.pem` dijalankan
  **sebelum** `--install-cert`, sehingga file sertifikat belum ada dan `yha.pem`
  terbuat 0 byte → haproxy gagal start → port 443 mati.
- Sekarang `yha.pem` dibuat **setelah** `--install-cert`, dengan pengecekan
  sertifikat ada dan tidak kosong (bila kosong → instalasi berhenti dengan pesan
  jelas), plus regenerasi `yha.pem` tepat sebelum haproxy pertama kali start.

### A3 — Loop start service sekarang memeriksa hasil
- Sebelumnya loop `systemctl enable/start/restart` tidak pernah memeriksa exit
  status dan selalu mencetak "Done!", lalu script reboot dengan service mati.
- Sekarang: bila `enable`/`restart` gagal, atau service tidak aktif setelah
  restart (`systemctl is-active`), instalasi **berhenti** dengan pesan error +
  perintah untuk cek log (`systemctl status …`, `journalctl -u … -n 50`).
  Tidak ada lagi reboot dengan service mati.

### Phone-home Telegram pemilik — DIHAPUS total
- Token bot + chat ID pemilik yang di-hardcode di `setup.sh` **dihapus**
  (diganti string kosong; nilainya tidak dicatat di mana pun).
- Flag `ENABLE_*_NOTIFICATION` default menjadi `false`.
- Penulisan bot pemilik ke `/root/.vars` dihapus; fungsi
  `send_telegram_notification()` kini no-op bila tidak ada bot yang
  dikonfigurasi admin sendiri.
- Fungsi pengumpul fingerprint server `get_system_info()` (IP, kota, ISP, OS,
  kernel) dihapus; pesan selesai install tidak lagi memuat data server.
- Pencarian repo-wide memastikan token hardcode itu hanya ada di `setup.sh`.
- **Setelah install:** isi bot Telegram milikmu sendiri lewat menu →
  Setup Bot Telegram. Sebelum itu, perintah tambah user akan menampilkan
  peringatan "notification skipped" yang tidak berbahaya.

### Dropbear — kunci host dibuat lokal
- Sebelumnya `dropbear_dss_host_key` diunduh dari repo publik (kunci yang sama
  untuk semua instalasi) dan di-`chmod +x` (salah — file kunci bukan executable).
- Sekarang kunci DSS baru di-generate di VPS sendiri saat install
  (`dropbearkey -t dss`), permission `600`. `dropbearkey` tersedia dari paket
  `dropbear` yang sudah di-install script ini; bila tidak ditemukan, install
  lanjut dengan pesan yang jelas.

### Fork — semua unduhan teks diarahkan ke repo ini
- Sebelumnya `setup.sh` mengunduh config xray + `menu.sh` +
  `package-gohide.sh` dari repo asli saat install, sehingga file perbaikan
  yang ditimpa ke clone akan **tertimpa lagi** oleh versi asli.
- Sekarang semua URL unduhan untuk file yang ada di fork ini diarahkan ke
  `raw.githubusercontent.com/roodyzain7/sc-vpn-fixed/main/...` — berlaku di
  `setup.sh` (17 URL), `menu.sh` (40 URL), `package-gohide.sh` (20 URL),
  `update.sh` (`GITHUB_BASE`, 20 file), `install.md`, `uninstall.md`, dan
  `project/features` / `plugin/README.md`.
- **Yang tetap mengunduh dari repo asli** (sengaja, karena file-nya binary dan
  tidak ada di fork ini):
  - `fodder/udp/udp-custom-linux-amd64` (binary 4,7 MB)
  - `BadVPN-UDPWG/badvpn` (binary 412 KB)
  - `fodder/openvpn/openvpn.zip` (arsip 10 KB)
- **Perbaikan typo nama file di `update.sh`** (tambahan di luar perbaikan
  awal): `update.sh` mengunduh `project/delvmess`, `delvless`, `deltrojan`,
  `delshadowsocks`, `delssh` — kelima nama itu **tidak ada** di repo asli
  (file aslinya `dellvmess` dst., dobel `l`), jadi update 5 perintah hapus
  akun itu 404 di repo asli. Di fork ini sumber unduhannya dibetulkan ke
  `dell*`; nama perintah terpasang di `/usr/bin` (`delvmess` dst.) tidak
  berubah.
- **Yang TIDAK ada di fork ini:**
  - `img/*.png` — hanya gambar dokumentasi README asli, tidak dipakai install.
  - `fodder/dropbear/dropbear_dss_host_key` — kunci privat host yang sama
    untuk semua instalasi di repo asli; sengaja **tidak** disertakan.
    Setup fork ini men-generate kunci baru secara lokal (lihat perbaikan
    Dropbear di atas).
- **Bug hulu yang dibiarkan:** `menu.sh` mengunduh `project/limitssh` —
  file itu **tidak ada** di repo asli (yang ada `limitip` dan `limitipssh`),
  jadi unduhan itu 404 di repo asli maupun di fork ini. Dibiarkan apa adanya
  karena niat aslinya tidak bisa dipastikan tanpa log; menu tetap jalan,
  perintah `limitssh` saja yang tidak terpasang.

## Yang sengaja TIDAK diubah
- **URL unduh acme.sh** (`acme-install.netlify.app`, bukan repo resmi acme.sh)
  — dicek 4 Des 2026 dan masih merespons HTTP 200, jadi dibiarkan apa adanya.
- **HAProxy 3.0 dari PPA `vbernat/haproxy-3.0`** — bila paket tidak tersedia,
  install tetap lanjut tanpa haproxy; butuh log VPS untuk memastikan.
- **Download config yang gagal tapi non-fatal** (`wget` gagal hanya mencetak
  pesan lalu lanjut) — butuh log VPS untuk memastikan.
- **`payload_backend` haproxy** (round-robin ke semua port xray) — hanya jalur
  fallback/payload, bukan alur WS utama.
- **OpenVPN port 1194** — konfigurasinya ada di dalam `openvpn.zip` yang tidak
  dibuka saat review.
- **Inkonsistensi service dropbear** (unit systemd dihapus, lalu dijalankan via
  init script) — catatan: dengan A3, bila `dropbear.service` gagal restart,
  instalasi kini akan berhenti di situ. Bila itu terjadi, periksa init script
  `/etc/init.d/dropbear`.
- **Aturan iptables UDP 53 → 5300 (SlowDNS)** — bisa gagal di VPS NAT/container;
  non-fatal, SlowDNS mati.
- **`encrypt.sh`** — utilitas dev penulis asli untuk mengobfuskasi script
  dengan `shc`; tidak dipakai oleh install, dibiarkan byte-identik.
- **Atribusi penulis asli** (copyright di `setup.sh`, `install.md`,
  `uninstall.md`) tetap dipertahankan sebagaimana lisensi MIT.

## ⚠️ Peringatan
- **JANGAN jalankan di VPS yang sudah ada layanan live** (mis. VPS yang sudah
  menjalankan xray/nginx/bot/panel). Setup ini akan bentrok dan merusak layanan
  yang sedang jalan. Gunakan **VPS fresh** (Ubuntu 22.04/24.04 atau Debian 12/13).
- Fork ini tidak menambahkan cek lisensi/otorisasi server apa pun — install
  tetap gratis seperti repo asli.

## Verifikasi yang sudah dilakukan (tanpa install)
- `bash -n` lolos untuk `setup.sh`, `menu.sh`, `package-gohide.sh`,
  `update.sh`, `uninstall.sh`, `encrypt.sh`, `bbr.sh`, `gotop`,
  `BadVPN-UDPWG/ins-badvpn`, dan semua file script di `project/` yang diubah.
- Keempat `config.json`: valid JSON strict setelah baris `//` dihapus.
- Semua 88 file teks yang diambil dari repo asli terverifikasi byte-identik
  (ukuran file sama persis dengan listing GitHub); `project/logclear` (428
  byte, script bash dengan satu byte NUL di akhir file asli) disalin
  byte-identik.
- Grep: 0 marker lama (`#vmess`/`#vless`/`#trojan`/`#ssws`/`#ssgrpc`)
  tersisa sebagai jangkar; 0 token/chat ID pemilik; 0 URL unduhan di fork
  yang masih mengarah ke repo asli untuk file yang ADA di fork.
- Simulasi perintah `sed` tambah user (WS + gRPC untuk vmess, WS untuk
  vless/trojan/shadowsocks) pada salinan di `/tmp`: user tersisip setelah marker
  baru dan hasil akhirnya valid JSON (dengan strip komentar gaya xray).
- Setiap file teks yang diunduh `setup.sh` / `menu.sh` / `package-gohide.sh` /
  `update.sh` saat install ada di fork ini — kecuali 3 file binary di atas
  yang sengaja tetap dari repo asli.

## Yang belum terverifikasi (butuh VPS fresh)
- Install end-to-end di VPS kosong.
- `xray run -test -config /etc/xray/vmess/config.json` dan
  `systemctl status vmess@config haproxy --no-pager` setelah install — ini
  perintah penentu untuk memastikan A1/A2 memang yang menimpa instalasi kamu.
- Tambah user lewat menu (`add-vmess` dkk.) lalu cek akun benar-benar connect.
- `update.sh` setelah install (mengunduh 20 file perintah dari fork ini).

## Isi fork (111 file)
- `setup.sh` (diperbaiki) + `menu.sh`, `package-gohide.sh`, `update.sh`,
  `uninstall.sh`, `bbr.sh`, `encrypt.sh`, `gotop`, `install.md`,
  `uninstall.md`, `LICENSE`, `AGENTS.md`, `.gitignore`
- `VMess-VLESS-Trojan+Websocket+gRPC/` — 4 template `config.json` (diperbaiki)
- `project/` — 60 file perintah manajemen akun (16 di antaranya diperbaiki)
- `fodder/` — config haproxy/nginx/dropbear/websocket/contoh (tanpa kunci
  privat `dropbear_dss_host_key` dan tanpa `openvpn.zip` / `udp-custom`)
- `BadVPN-UDPWG/` — service badvpn + installer (tanpa binary `badvpn`)
- `plugin/README.md`

## File yang diubah dari repo asli (28 file)
- `setup.sh`
- `VMess-VLESS-Trojan+Websocket+gRPC/vmess/config.json`
- `VMess-VLESS-Trojan+Websocket+gRPC/vless/config.json`
- `VMess-VLESS-Trojan+Websocket+gRPC/trojan/config.json`
- `VMess-VLESS-Trojan+Websocket+gRPC/shadowsocks/config.json`
- `project/addvmess`, `project/addvless`, `project/addtrojan`,
  `project/addshadowsocks`, `project/addvmessjson.sh`,
  `project/renewaccvmess.sh`, `project/renewaccvless.sh`,
  `project/renewacctrojan.sh`, `project/renewshadowsocks.sh`,
  `project/trialvmess`, `project/trialvless`, `project/trialtrojan`,
  `project/trialshadowsocks`, `project/menuvmess`, `project/menuvless`,
  `project/menutrojan`
- `menu.sh`, `package-gohide.sh`, `update.sh`, `install.md`, `uninstall.md`,
  `AGENTS.md` — hanya repoint URL unduhan ke fork ini (isi lain byte-identik)
- `README.md` — ditulis ulang untuk fork ini
