# SOP Instalasi Mini PC CCTV SPPG – Copas

Dec 4, 2026 · @Yusuf · Ringkasan dari Panduan CCTV SPPG BGN v4.2

## 0. Data Jaringan (ganti sesuai lokasi)

| Perangkat | IP |
| --- | --- |
| Modem / Gateway | 192.168.1.1 |
| NVR / DVR | 192.168.1.2 |
| Mini PC | 192.168.1.3 |
| Subnet | /24 (255.255.255.0) |

**Penting:** IP NVR dan Mini PC dibuat **statis** supaya tidak berubah/bentrok dengan DHCP modem. Kalau modem membagi DHCP mulai dari .2, set IP statis di luar range DHCP atau reserve di modem.

Alur: Kabel → Ubuntu → Tes koneksi → Login Dashboard → VPN → Agen → Tambah NVR → Tambah Channel → Label Ruangan → BAST.

## 1. Persiapan & Kabel

- Mini PC: Ubuntu minimal 24.04 LTS (disarankan 26.04), monitor, keyboard, mouse, HDMI.
- Pilih salah satu: LAN Mini PC → NVR langsung, **atau** Mini PC + NVR ke switch/router yang sama (paling umum), **atau** port LAN kedua NVR.
- Rapikan kabel dengan cable tie, Mini PC di tempat kering & berventilasi, dekat NVR.
- Siapkan: password Ubuntu, username/password NVR, **ID SPPG** & **email Kepala SPPG** (terdaftar di SIPHR), akun SSO BGN.

Cek versi Ubuntu (buka Terminal: `Ctrl + Alt + T`):

```
lsb_release -d
```

Copas di Terminal: **Ctrl + Shift + C** (salin) / **Ctrl + Shift + V** (tempel).

## 2. Set IP Statis Mini PC (192.168.1.3)

Lihat nama koneksi kabel:

```
nmcli -t -f NAME,DEVICE,TYPE con show
```

Set IP statis (otomatis ambil koneksi ethernet yang aktif):

```
CON=$(nmcli -t -f NAME,TYPE con show --active | grep ethernet | head -1 | cut -d: -f1)
sudo nmcli con mod "$CON" ipv4.method manual ipv4.addresses 192.168.1.3/24 ipv4.gateway 192.168.1.1 ipv4.dns "192.168.1.1 8.8.8.8"
sudo nmcli con up "$CON"
```

Cek hasil:

```
ip -4 a | grep 192.168.1
ip route | grep default
```

Harus tampil `inet 192.168.1.3/24` dan `default via 192.168.1.1`.

Kembalikan ke DHCP jika perlu:

```
sudo nmcli con mod "$CON" ipv4.method auto ipv4.addresses "" ipv4.gateway "" ipv4.dns "" && sudo nmcli con up "$CON"
```

### Set IP Statis lewat GUI (alternatif tanpa Terminal)

1. Klik pojok kanan atas (ikon jaringan) → **Settings** → menu **Network**.
2. Di bagian **Wired**, klik ikon roda gigi ⚙.
3. Buka tab **IPv4**, ubah **IPv4 Method** ke **Manual**.
4. Isi **Addresses**: Address `192.168.1.3`, Netmask `255.255.255.0`, Gateway `192.168.1.1`.
5. **DNS**: matikan Automatic, isi `192.168.1.1, 8.8.8.8`.
6. Klik **Apply**, lalu matikan dan nyalakan lagi toggle **Wired** agar IP baru aktif.
7. Cek di Terminal: `ip -4 a | grep 192.168.1` harus tampil `192.168.1.3/24`.

Kembali ke DHCP: tab IPv4 → **Automatic (DHCP)** → Apply → toggle Wired off/on.

## 2A. Install Google Chrome

Panduan BGN menyarankan Chrome untuk Dashboard CCTV. Paket Chrome hanya untuk Mini PC 64-bit Intel/AMD (amd64).

**Cara CLI (Terminal):**

```
cd ~ && wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome-stable_current_amd64.deb
rm -f google-chrome-stable_current_amd64.deb
google-chrome --version
```

Buka Chrome dari Terminal (atau cari "Chrome" di menu aplikasi):

```
google-chrome https://cctv-sipgn.bgn.go.id/sign-in &
```

**Cara GUI (Desktop):**

1. Buka **Firefox** (bawaan Ubuntu) → ke **google.com/chrome** → **Download Chrome**.
2. Pilih **64 bit .deb (For Debian/Ubuntu)** → **Accept and Install**.
3. Buka folder **Downloads** → klik kanan file `google-chrome-stable_current_amd64.deb` → **Open With App Center** → **Install** → masukkan password Ubuntu.
4. Jika App Center gagal/tidak muncul: klik kanan area kosong di folder Downloads → **Open in Terminal**, lalu jalankan:

```
sudo apt install -y ./google-chrome-stable_current_amd64.deb
```

5. Buka Chrome dari menu aplikasi, klik kanan ikonnya di dock → **Pin to Dash** agar mudah dibuka.

Update Chrome ikut otomatis lewat `sudo apt update && sudo apt upgrade`.

## 3. Install Tool Dasar & Tes Koneksi

```
sudo apt update && sudo apt install -y curl wget netcat-openbsd
```

Tes ke NVR, modem, internet:

```
ping -c 4 192.168.1.2
ping -c 4 192.168.1.1
ping -c 4 google.com
```

Tes port NVR (80 = web, 554 = RTSP, 8000 = SDK Hikvision):

```
nc -zv 192.168.1.2 80
nc -zv 192.168.1.2 554
```

✅ Berhasil: `64 bytes from ...` dan `0% packet loss`, port `succeeded`. ❌ Gagal (`Destination Host Unreachable` / timeout): cek kabel, IP NVR, satu segmen, atau **Client Isolation** di modem (sering di Fiberhome IndiHome).

📸 Screenshot hasil `ping -c 4 google.com` untuk bukti ke Tim BGN.

## 4. Login Dashboard & Tahap 1

1. Di Mini PC buka Chrome: **https://cctv-sipgn.bgn.go.id/sign-in** → **Masuk dengan SSO**.
2. Cek nama akun (kanan atas) & nama unit SPPG sesuai lokasi.
3. **Tahap 1/6:** klik blok biru unduh Panduan CCTV → status jadi **Sudah dibuka**.

Biarkan browser & Terminal terbuka berdampingan.

## 5. Install VPN (Tahap 2/6)

Perintah utama:

```
curl https://vpn-cctv.bgn.go.id/setup-linux | sudo bash
```

Jika error `curl: No such file or directory`, pakai alternatif (huruf **O** besar):

```
wget -O- https://vpn-cctv.bgn.go.id/setup-linux | sudo bash
```

Isi saat diminta:

- Password Ubuntu (tidak tampil saat diketik, tetap ketik + Enter)
- `Site ID:` → ID SPPG
- `Email kepala site:` → email Kepala SPPG

✅ Berhasil jika muncul: `Tailscale lokal siap (10.128.x.x)` → `Site terikat. Enrollment ditutup.` → `Selesai.`

Verifikasi VPN:

```
ip a | grep -A3 tailscale0
tailscale status
ping -c 4 argus-core-sipgn.bgn.go.id
```

✅ Ada `tailscale0` dengan IP `10.128.x.x`, status tampil ID SPPG & server VPN, ping `0% packet loss`.

Di Dashboard klik **\[Tandai selesai\]** → indikator VPN hijau.

## 6. Install Agen (Tahap 3/6)

**Cara A – Salin perintah (utama):**

1. Dashboard → **Pengaturan > Profil** → panel **Instalasi agen** → cek SPPG ID.
2. Klik **\[Buat & salin perintah\]** → tempel di Terminal → Enter → isi password Ubuntu.
3. Format perintahnya seperti ini (token unik, **jangan diketik manual, selalu salin dari Dashboard**):

```
wget -nv -O install-<KODE>.sh 'https://simv-sipgn.bgn.go.id/api/v1/install/<TOKEN>' && sudo bash install-<KODE>.sh
```

Token ada batas waktu. Jika kedaluwarsa/gagal → klik **\[Buat & salin perintah baru\]**.

**Cara B – Unduh script:** expand **Cara lain: unduh script** → **\[Unduh script\]**, lalu:

```
cd ~/Downloads
ls install-*.sh
sudo bash install-*.sh
```

✅ Berhasil: `[SUCCESS]`, `[OK]`, `Active: active (running)`.

Hapus script (wajib, berisi secret key):

```
rm -f ~/install-*.sh ~/Downloads/install-*.sh
```

Restart & cek agen:

```
sudo systemctl restart onvif-agent
sudo systemctl status onvif-agent --no-pager
```

Jika `inactive`/`failed`, ambil log (tutup bagian password/API key sebelum screenshot):

```
sudo journalctl -u onvif-agent -n 50 --no-pager
```

Di Dashboard klik **\[Cek install agent\]** → status **Berhasil terinstall**.

⚠️ Jangan kirim perintah/script agen di grup chat atau screenshot. 1 script = 1 SPPG.

## 7. Tambah NVR (Tahap 4/6)

Dashboard → **Tambah NVR/DVR** (atau **\[Atur\]** jika IP NVR terdeteksi otomatis):

| Kolom | Isi |
| --- | --- |
| Nama NVR | `NVR-SPPG-NAMALOKASI` (huruf kapital, tanpa spasi) |
| Alamat IP | `192.168.1.2` |
| Username / Password | akun NVR |
| Maks stream | 10 |

Klik **\[Simpan NVR/DVR\]** → tunggu **Berhasil disimpan / Terhubung**. Setelah Terhubung bisa **\[Kelola channel\] → \[Cari channel\]** untuk deteksi kamera otomatis.

Jika gagal/tidak terdeteksi: cek ping & port di Langkah 3, cek user/pass, cek Client Isolation. Channel tetap bisa ditambah manual (Langkah 8).

## 8. Tambah Channel Kamera (Tahap 5/6)

Klik **Tambah channel** → pilih NVR (`NAMA.192.168.1.2`) atau **Tanpa NVR/DVR**.

| Kolom | Isi |
| --- | --- |
| Alamat IP | `192.168.1.2` saja (tanpa `rtsp://`, tanpa `:554`, tanpa path) |
| Username / Password | akun NVR |
| Nama kamera | `CAM-01`, `DAPUR-1` (kapital, tanpa spasi) |
| Jumlah kamera | **1 dulu** untuk uji, setelah Terhubung baru tambah |
| Port | 554 |
| Streaming channel | `/Streaming/Channels/101` (CH1), `201` (CH2), `301` (CH3), dst. |

Klik **\[Simpan & cek koneksi\]** → harus **Terhubung**. Minimal 1 channel Terhubung agar Beranda terbuka.

Contoh RTSP lengkap (untuk tes di VLC laptop):

```
rtsp://USER:PASS@192.168.1.2:554/Streaming/Channels/101
```

Path umum per merek (cek lagi sesuai model):

- Hikvision / Hilook: `/Streaming/Channels/101` (main), `/102` (sub)
- Dahua / Imou: `/cam/realmonitor?channel=1&subtype=0`
- Lainnya: cari "\[merek\] RTSP URL", ispyconnect.com/man.aspx, atau ONVIF Device Manager.

Jika tidak Terhubung: klik ikon **(i)** untuk lihat penyebab; cek kabel/daya kamera, IP, user/pass.

## 9. Label Ruangan (Tahap 6/6)

**Atur label ruangan** → pilih kamera → **\[Atur\]** → pilih ruangan wajib (10 ruangan utama) hingga biru → **\[Simpan\]**. Boleh 1 kamera untuk 2 label jika memang terlihat.

Cek akhir di Dashboard:

- **Pengaturan > Profil:** lokasi & koordinat benar (**\[Ambil posisi saat ini\]**), panel Perangkat menampilkan hostname Mini PC + versi Agent + **Terhubung**.
- **Pengaturan > Perangkat:** NVR & kamera status **Terhubung**.
- Beranda: reminder setup hilang (6/6 selesai).

## 10. Cek Cepat Sekali Jalan (Copas)

```
echo "== IP =="; ip -4 a | grep -E "192.168|10.128"
echo "== NVR =="; ping -c 2 192.168.1.2
echo "== RTSP =="; nc -zv -w 3 192.168.1.2 554
echo "== INTERNET =="; ping -c 2 google.com
echo "== VPN =="; tailscale status | head -5
echo "== BGN =="; ping -c 2 argus-core-sipgn.bgn.go.id
echo "== AGEN =="; systemctl is-active onvif-agent
```

## 11. Ceklis Akhir & Report Kerja (dengan Foto)

Pekerjaan selesai jika semua poin OK dan fotonya lengkap. Foto = foto HP, SS = screenshot layar Mini PC (`Print Screen`, tersimpan di folder Pictures/Screenshots). Jangan sampai password, token, atau perintah instalasi agen terlihat di foto/SS.

Untuk SS jaringan sekaligus, jalankan blok **Cek Cepat** di bagian 10.

### A. Fisik & Perangkat

| No | Poin | Cara cek | Hasil OK | Bukti | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | CCTV & NVR merekam | Lihat monitor NVR | Semua kamera tampil live | Foto monitor live view |  |
| 2 | Playback rekaman | Putar ulang rekaman di NVR | Rekaman bisa diputar | Foto layar playback |  |
| 3 | Posisi Mini PC | Lihat lokasi | Kering, berventilasi, dekat NVR | Foto Mini PC + sekitarnya |  |
| 4 | Kabel LAN | Cek port Mini PC & NVR/switch | Lampu port menyala | Foto port & jalur kabel |  |
| 5 | Listrik & kabel rapi | Cek stopkontak & cable tie | Aman, tidak mudah tersenggol | Foto kerapian kabel |  |
| 6 | Serial Number Mini PC | Lihat stiker bawah Mini PC | SN terbaca | Foto stiker SN |  |

### B. Jaringan Lokal & Internet

| No | Poin | Perintah | Hasil OK | Bukti | Status |
| --- | --- | --- | --- | --- | --- |
| 7 | IP Mini PC statis | `ip -4 a \| grep 192.168` | `192.168.1.3/24` | SS |  |
| 8 | Gateway benar | `ip route \| grep default` | `default via 192.168.1.1` | SS |  |
| 9 | Ping modem | `ping -c 4 192.168.1.1` | 0% packet loss | SS |  |
| 10 | Ping NVR | `ping -c 4 192.168.1.2` | 0% packet loss | SS |  |
| 11 | Port RTSP NVR | `nc -zv 192.168.1.2 554` | `succeeded` | SS |  |
| 12 | Ping internet (IP) | `ping -c 4 8.8.8.8` | 0% packet loss | SS |  |
| 13 | Ping internet (DNS) | `ping -c 4 google.com` | 0% packet loss | SS |  |

Jika no. 12 OK tapi no. 13 gagal, masalahnya di DNS: cek isian DNS IP statis.

### C. Sistem Mini PC

| No | Poin | Perintah / Cara | Hasil OK | Bukti | Status |
| --- | --- | --- | --- | --- | --- |
| 14 | Versi Ubuntu | `lsb_release -d` | 24.04 LTS atau lebih baru | SS desktop + terminal |  |
| 15 | Hostname sesuai SPPG | `hostname` | contoh `sppg-kebonsirih` | SS |  |
| 16 | Google Chrome | `google-chrome --version` | Versi tampil | SS |  |
| 17 | Remote (opsional) | Buka RustDesk | ID tercatat | Catat ID di form |  |

### D. Integrasi BGN

| No | Poin | Perintah / Cara | Hasil OK | Bukti | Status |
| --- | --- | --- | --- | --- | --- |
| 18 | VPN aktif | `tailscale status` | Online, IP 10.128.x.x | SS |  |
| 19 | Ping server BGN | `ping -c 4 argus-core-sipgn.bgn.go.id` | 0% packet loss | SS |  |
| 20 | Agen berjalan | `systemctl status onvif-agent --no-pager` | `active (running)` | SS |  |
| 21 | Script agen dihapus | `ls ~/Downloads/install-*.sh ~/install-*.sh` | `No such file` | SS |  |
| 22 | Onboarding Dashboard | Dashboard CCTV | 6/6 tahap hijau | SS |  |
| 23 | NVR terhubung | Pengaturan > Perangkat | Status NVR Terhubung | SS |  |
| 24 | Channel kamera | Pengaturan > Perangkat > Kamera | Jumlah Terhubung = jumlah kamera | SS |  |
| 25 | Label ruangan | Beranda > Kamera di 10 ruangan | 10/10 atau sesuai lokasi | SS |  |
| 26 | Profil & lokasi | Pengaturan > Profil | Wilayah, koordinat, hostname, agen Terhubung | SS |  |

### E. Serah Terima

| No | Poin | Hasil OK | Bukti | Status |
| --- | --- | --- | --- | --- |
| 27 | Penjelasan ke pihak SPPG | Kepala SPPG paham cek status & kontak bantuan | Foto bersama di lokasi |  |
| 28 | BAST ditandatangani | TTD teknisi + TTD & stempel Kepala SPPG | Foto BAST |  |

Data BAST: ID SPPG, Serial Number Mini PC, jumlah kamera & status, IP NVR (192.168.1.2), IP VPN Tailscale (10.128.x.x), ceklis tercentang, TTD teknisi + TTD & stempel Kepala SPPG.

### Template Report ke Tim (copas WA)

```
LAPORAN INSTALASI MINI PC - INTEGRASI CCTV BGN

Tanggal        :
Teknisi        :
Nama SPPG      :
ID SPPG        :
Alamat         :

PERANGKAT
Hostname       :
SN Mini PC     :
Versi Ubuntu   :
Merek NVR      :
Jumlah Kamera  :

JARINGAN
IP Modem       : 192.168.1.1  | Ping : OK / GAGAL
IP NVR         : 192.168.1.2  | Ping : OK / GAGAL
IP Mini PC     : 192.168.1.3 (statis)
Internet       : OK / GAGAL
IP VPN         : 10.128.x.x   | Ping BGN : OK / GAGAL

STATUS BGN
Agen           : active (running) / gagal
Onboarding     : .../6 tahap
NVR            : Terhubung / Gagal
Kamera         : ... Terhubung dari ...
Label Ruangan  : .../10
Remote ID      : (opsional)

HASIL          : SELESAI / PENDING
Kendala        :
Tindak lanjut  :

Foto terlampir : ... file (fisik, SS terminal, SS dashboard, BAST)
```

Nama file foto disarankan: `IDSPPG_NO_poin.jpg`, contoh `8DZVBN_09_ping-modem.jpg`, agar mudah dicocokkan dengan nomor ceklis.

## 12. Bantuan BGN

- WhatsApp: **081110008008** (kirim "Halo BGN")
- Email: **saluran\_integrasicctv@bgn.go.id** — Subjek: `[ID SPPG] - [Nama SPPG] - Integrasi CCTV`
- Lampirkan: screenshot error Terminal / ping / tailscale status, foto jalur kabel, IP NVR lokal, IP VPN Mini PC.
