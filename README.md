# Echo Service: TCP vs UDP

Proyek Jaringan Komputer: Project Based Learning 2 (Application Layer dan Transport Layer).

Layanan **Echo Server** (request-response sederhana) diimplementasikan dalam dua versi dengan fungsi dan beban kerja yang identik, lalu dibandingkan menggunakan Wireshark pada dua kondisi jaringan:

1. **Jaringan normal**: tiga kali pengujian per protokol.
2. **Skenario kehilangan paket (loss)**: satu kali pengujian per protokol, dengan paket sengaja dibuang.

| Versi | Socket | Port |
|---|---|---|
| A (TCP) | `SOCK_STREAM` | 5001 |
| B (UDP) | `SOCK_DGRAM` | 5002 |

Alur: client mengirim satu pesan 64 byte, server membalas dengan isi yang sama persis, lalu client mengirim pesan berikutnya sampai 100 pesan. Client mencatat RTT tiap pesan, integritas balasan, connect time (khusus TCP), jumlah pesan hilang (khusus UDP), dan throughput.

## Struktur Berkas

```
src/
├── config.py        # port, jumlah pesan, ukuran pesan, timeout UDP, pembuat payload
├── tcp_server.py    # server echo TCP
├── tcp_client.py    # client TCP (mengukur connect time, RTT, throughput)
├── udp_server.py    # server echo UDP
├── udp_client.py    # client UDP (mengukur RTT, pesan hilang, throughput)
└── README.md
```

Berkas yang dikumpulkan bersama kode (lihat bagian "Isi Pengumpulan"): laporan PDF, berkas capture `.pcapng`, dan hasil CSV.

## Persyaratan

- Python 3.8 atau lebih baru (hanya memakai pustaka standar, tanpa instalasi tambahan)
- Wireshark (dengan Npcap pada Windows) untuk pengamatan trafik
- Untuk skenario loss: **Clumsy** (Windows), dijalankan sebagai Administrator

## Konfigurasi (`config.py`)

| Parameter | Nilai | Keterangan |
|---|---|---|
| `TCP_PORT` | 5001 | port server TCP |
| `UDP_PORT` | 5002 | port server UDP |
| `NUM_MESSAGES` | 100 | jumlah pesan per pengujian |
| `MSG_SIZE` | 64 | ukuran payload tiap pesan (byte) |
| `UDP_TIMEOUT` | 1.0 | detik; UDP dianggap hilang jika tidak ada balasan |

Kedua versi memakai `config.py` yang sama sehingga beban kerjanya identik.

## Opsi Baris Perintah

| Program | Opsi | Default |
|---|---|---|
| `tcp_server.py`, `udp_server.py` | `--host` | `0.0.0.0` (semua interface, agar bisa diakses dari LAN) |
| | `--port` | sesuai `config.py` |
| `tcp_client.py`, `udp_client.py` | `--host` | `127.0.0.1` |
| | `--port` | sesuai `config.py` |

## Menjalankan di Localhost (uji cepat)

Terminal 1: `python tcp_server.py`
Terminal 2: `python tcp_client.py`

Hentikan server TCP dengan `Ctrl+C`, lalu ulangi dengan `udp_server.py` dan `udp_client.py`.

Untuk capture Wireshark pada localhost, pilih interface **Adapter for loopback traffic capture** (Windows) atau `lo` (Linux).

## Menjalankan di LAN (dua perangkat)

### Topologi

Dua perangkat fisik berada dalam satu jaringan lokal (contoh: hotspot HP):

| Perangkat | Peran | IP pengujian normal | IP skenario loss | Subnet Mask |
|---|---|---|---|---|
| Laptop A | Server | 10.185.237.55 | 10.210.3.55 | 255.255.255.0 |
| Laptop B | Client | 10.185.237.220 | 10.210.3.220 | 255.255.255.0 |
| HP (hotspot) | Gateway | 10.185.237.53 | (lihat `ipconfig`) | 255.255.255.0 |

Pengujian normal dan skenario loss dijalankan pada jaringan hotspot yang berbeda, sehingga alamat IP-nya berbeda. Ganti IP di atas dengan IP milikmu. Wi-Fi kampus sering mengaktifkan *client isolation* sehingga dua perangkat tidak bisa saling terhubung; gunakan hotspot HP atau router sendiri.

### Langkah 1: Salin kode ke kedua perangkat

Salin seluruh isi folder `src/` ke Laptop A dan Laptop B. Pastikan Python terpasang (`python --version`).

### Langkah 2: Catat IP kedua perangkat

Di masing-masing laptop jalankan:

```
ipconfig
```

Catat **IPv4 Address**, **Subnet Mask**, dan **Default Gateway** pada bagian *Wireless LAN adapter Wi-Fi*. Kedua laptop harus berada pada segmen yang sama (tiga angka pertama IP sama, subnet mask sama).

### Langkah 3: Buka port di firewall Laptop A (server)

Buka **PowerShell sebagai Administrator**, lalu jalankan:

```
New-NetFirewallRule -DisplayName "Jarkom TCP 5001" -Direction Inbound -Protocol TCP -LocalPort 5001 -Action Allow
New-NetFirewallRule -DisplayName "Jarkom UDP 5002" -Direction Inbound -Protocol UDP -LocalPort 5002 -Action Allow
```

Pastikan juga profil jaringan Wi-Fi diatur ke **Private** (Settings, Network & Internet, Wi-Fi, pilih jaringan, Network profile type).

Catatan: `ping` dari client ke server dapat berakhir *Request timed out* walaupun jaringan normal, karena Windows memblokir ICMP echo masuk secara default. Ini tidak memengaruhi pengujian TCP dan UDP.

### Langkah 4: Siapkan Wireshark di Laptop A

1. Buka Wireshark, pilih interface **Wi-Fi** (bukan loopback).
2. Pada kolom **capture filter** (halaman awal, kolom hijau "...using this filter") isi:
   - TCP: `host <IP_CLIENT> and port 5001`
   - UDP: `host <IP_CLIENT> and port 5002`
3. Klik dua kali interface Wi-Fi untuk memulai capture **sebelum** menjalankan client.

Capture diambil di sisi **server** (Laptop A) pada semua pengujian, termasuk skenario loss.

### Langkah 5: Pengujian TCP

Di Laptop A (server):

```
python tcp_server.py
```

Muncul: `[TCP server] listening di 0.0.0.0:5001`

Di Laptop B (client):

```
python tcp_client.py --host <IP_SERVER>
```

Contoh: `python tcp_client.py --host 10.185.237.55`

Setelah client selesai (tercetak connect time, RTT, throughput), hentikan capture di Wireshark, simpan sebagai `capture_tcp_lan1.pcapng`, lalu hentikan server dengan `Ctrl+C`.

### Langkah 6: Pengujian UDP

Mulai capture baru dengan capture filter port 5002, lalu:

Di Laptop A:

```
python udp_server.py
```

Di Laptop B:

```
python udp_client.py --host <IP_SERVER>
```

Baca baris `pesan OK/rusak/hilang`, hentikan capture, dan simpan sebagai `capture_udp_lan1.pcapng`.

### Langkah 7: Ulangi dan simpan hasil

Ulangi langkah 5 dan 6 sebanyak tiga kali. Setiap client menulis hasil ke `results_tcp.csv` atau `results_udp.csv` di folder tempat program dijalankan, dan **menimpa** berkas dari run sebelumnya. Ganti nama berkas setelah tiap run, misalnya `results_tcp_lan1.csv`, `results_tcp_lan2.csv`, `results_udp_lan1.csv`, dan seterusnya.

## Skenario Kehilangan Paket (Loss)

Skenario ini mengulang pengujian yang sama (100 pesan × 64 byte) saat sebagian paket sengaja dibuang, untuk mengamati penanganan loss pada TCP dan UDP. Dijalankan **satu kali** per protokol.

### Menimbulkan loss dengan Clumsy

Di **Laptop A (server)**, jalankan **Clumsy sebagai Administrator**, lalu atur:

| Pengaturan | Nilai |
|---|---|
| Filter | `tcp.DstPort == 5001 or udp.DstPort == 5002` |
| Drop | dicentang, **Inbound** dicentang, **Outbound** tidak dicentang |
| Chance | 10% |

Klik **Start** sebelum client dijalankan, dan **Stop** setelah kedua pengujian selesai. Filter ini membuang sekitar 10% paket dari client menuju server pada port pengujian.

Catatan: Clumsy membuang paket di dalam host, setelah titik capture Wireshark. Karena itu paket yang dibuang tetap terlihat di capture server, tetapi server tidak memprosesnya dan tidak membalas.

### Langkah pengujian

1. Aktifkan Clumsy (pengaturan di atas) di Laptop A.
2. Mulai capture Wireshark di Laptop A dengan capture filter `host <IP_CLIENT> and port 5001` (TCP), jalankan server dan client TCP seperti Langkah 5. Setelah selesai simpan `capture_tcp_loss.pcapng`, lalu ganti nama `results_tcp.csv` menjadi `results_tcp_loss.csv`.
3. Ulangi untuk UDP dengan port 5002 (Langkah 6). Simpan `capture_udp_loss.pcapng` dan ganti nama `results_udp.csv` menjadi `results_udp_loss.csv`.
4. Hentikan Clumsy.

Contoh keluaran client pada satu pengujian loss (hasil akan berbeda tiap pengujian karena loss bersifat acak):

```
[TCP] connect time : 1080.728 ms
[TCP] pesan OK/rusak: 100/0 dari 100
[TCP] RTT min/avg/max: 7.416 / 27.152 / 621.311 ms
[TCP] throughput   : 0.0188 Mbps (payload, 2.7209 s)

[UDP] pesan OK/rusak/hilang: 91/0/9 dari 100
[UDP] RTT min/avg/max: 8.000 / 19.975 / 299.858 ms
[UDP] throughput   : 0.0047 Mbps (payload, 10.9359 s)
```

Cara membaca:

- **TCP** tetap menyelesaikan semua pesan (100/0), tetapi sebagian pesan lebih lambat (sekitar 220 ms ke atas) karena segmen dikirim ulang. Connect time bisa mencapai sekitar 1 detik bila SYN yang hilang.
- **UDP** tidak mengirim ulang: pesan yang hilang dihitung `LOST` setelah timeout 1 detik (`UDP_TIMEOUT`), sehingga waktu total pengiriman ikut membesar dan throughput turun.
- Throughput dihitung dari 100 pesan yang dikirim, termasuk yang hilang.

## Filter Wireshark untuk Analisis

Pasang pada bilah **display filter** setelah capture selesai.

### Pengujian normal

| Tujuan | Filter |
|---|---|
| Seluruh sesi TCP | `ip.addr == <IP_CLIENT> && tcp.port == 5001` |
| Seluruh sesi UDP | `ip.addr == <IP_CLIENT> && udp.port == 5002` |
| Handshake dan penutupan TCP | `ip.addr == <IP_CLIENT> && tcp.port == 5001 && tcp.len == 0` |
| Retransmisi TCP | `ip.addr == <IP_CLIENT> && tcp.port == 5001 && tcp.analysis.retransmission` |

### Skenario loss

| Tujuan | Filter |
|---|---|
| Retransmisi TCP (termasuk yang ditandai spurious) | `ip.addr == <IP_SERVER> && tcp.port == 5001 && (tcp.analysis.retransmission \|\| tcp.analysis.spurious_retransmission)` |
| SYN yang dikirim ulang (penyebab connect time besar) | `ip.addr == <IP_SERVER> && tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| Permintaan UDP dari client | `ip.src == <IP_CLIENT> && udp.port == 5002` |
| Balasan UDP dari server | `ip.src == <IP_SERVER> && udp.port == 5002` |
| Jeda lebih dari 200 ms antarpaket | `ip.addr == <IP_SERVER> && frame.time_delta_displayed > 0.2` |

Cara menghitung loss UDP: jumlah paket pada filter "Permintaan" dikurangi jumlah pada filter "Balasan" (lihat angka *Displayed* pada status bar). Pada pengujian loss, hasilnya 100 permintaan dan 91 balasan, sama dengan jumlah pesan `LOST` pada CSV. Cara cepat lain: Statistics, Conversations, tab UDP.

Untuk tampilan jeda waktu, ubah View, Time Display Format, **Seconds Since Previous Displayed Packet**.

Display filter dan capture filter memakai sintaks yang berbeda; jangan tertukar. Untuk berkas yang dikumpulkan, gunakan File, Export Specified Packets, **All packets: Displayed** setelah memasang display filter agar capture hanya berisi lalu lintas pengujian.

## Format Keluaran CSV

```
seq,rtt_ms,status
1,14.6660,OK
2,10.2310,OK
...
```

`status` bernilai `OK`, `CORRUPT` (balasan berbeda dari pesan asli), atau `LOST` (UDP, tidak ada balasan dalam batas waktu; `rtt_ms` kosong).

## Berkas Hasil

| Berkas | Isi |
|---|---|
| `results_tcp_lan1.csv` sampai `results_tcp_lan3.csv` | RTT per pesan, TCP, jaringan normal |
| `results_udp_lan1.csv` sampai `results_udp_lan3.csv` | RTT per pesan, UDP, jaringan normal |
| `results_tcp_loss.csv` | RTT per pesan, TCP, skenario loss |
| `results_udp_loss.csv` | RTT per pesan, UDP, skenario loss |
| `capture_tcp.pcapng`, `capture_udp.pcapng` | Capture pengujian normal (sesi yang dilaporkan) |
| `capture_tcp_loss.pcapng`, `capture_udp_loss.pcapng` | Capture skenario loss |

## Isi Pengumpulan

Format nama: `TUGAS_BESAR_JARKOM_KELOMPOK_[XX].zip`, berisi:

```
LAPORAN_KELOMPOK_[XX].pdf
capture_tcp.pcapng
capture_udp.pcapng
capture_tcp_loss.pcapng
capture_udp_loss.pcapng
src/            (kode program, README ini)
```

## Pemecahan Masalah

| Gejala | Kemungkinan penyebab dan solusi |
|---|---|
| `can't open file '...tcp_server.py'` | Terminal tidak berada di folder berisi berkas. Pindah dengan `cd`, atau buka foldernya di VS Code. |
| `WinError 10048` (alamat sudah dipakai) | Server lama masih berjalan. Hentikan dengan `Ctrl+C`, atau cari dengan `netstat -ano \| findstr :5002` lalu `taskkill /PID <PID> /F`. |
| Client TCP timeout atau *connection refused* | Server belum berjalan, IP salah, aturan firewall belum dibuat, atau client isolation pada jaringan. |
| UDP: semua pesan `LOST` | Aturan firewall UDP 5002 belum dibuat, atau jaringan memblokir antarperangkat. Jika Clumsy aktif, periksa peluang drop (jangan 100%). |
| Capture Wireshark berisi lalu lintas lain | Pasang capture filter sebelum mulai, atau gunakan display filter lalu Export Displayed. |
| Kolom filter Wireshark merah | Sintaks salah: gunakan sintaks display filter (`ip.addr == ...`), bukan capture filter (`host ...`). |
| Clumsy aktif tetapi tidak ada loss | Clumsy belum dijalankan sebagai Administrator, tombol Start belum ditekan, atau filter salah (pastikan port dan arah Inbound). |
| Hasil uji normal tiba-tiba ada loss atau lonjakan RTT | Clumsy masih berjalan. Klik Stop sebelum pengujian normal. |
| Connect time TCP sekitar 1 detik | Biasanya SYN pertama hilang dan dikirim ulang setelah sekitar 1 detik (terjadi pada skenario loss). |

## Membersihkan Aturan Firewall

Setelah pengujian selesai, hapus aturan yang dibuat (PowerShell Administrator):

```
Remove-NetFirewallRule -DisplayName "Jarkom*"
```
