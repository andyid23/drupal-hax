Ringkasan
---------

Mencoba memasang **OpenVPN server** (script `openvpn-install.sh` dari `github.com/angristan/openvpn-install`) di dalam container Docker. Server _berhasil terinstall_ — sertifikat, config, dan key lengkap — tetapi **proses OpenVPN tidak bisa berjalan** karena container tidak punya akses ke perangkat **TUN** (TUN/TAP tunnel device).

Status akhir
------------

*   ✅ OpenVPN 2.6.14 terinstall
*   ✅ Sertifikat server + client `bangandy` dibuat di `/etc/openvpn/server/easy-rsa/pki/`
*   ✅ Config `/etc/openvpn/server/server.conf` sudah diperbaiki
*   ✅ Key `tc.key` (tls-crypt) dibuat
*   ❌ OpenVPN **tidak jalan** — gagal dengan error fatal TUN

Error fatal (akar masalah)
--------------------------

    ERROR: Cannot ioctl TUNSETIFF tun: Operation not permitted (errno=1)
    Exiting due to fatal error

**Penyebab:** container Docker dijalankan tanpa kapabilitas `NET_ADMIN`/`SYS_ADMIN` dan tanpa pemetaan perangkat `/dev/net/tun`. Device node `/dev/net/tun` memang ada (major 10, minor 200), tapi kernel menolak `ioctl TUNSETIFF` karena container kekurangan izin.

Ini **bukan** masalah config OpenVPN — ini masalah cara container dijalankan. Tidak ada perubahan config yang bisa memperbaikinya.

Urutan error yang ditemui saat instalasi
----------------------------------------

1.  `wget: command not found` → pakai `curl` (wget tidak terpasang).
2.  `curl -O openvpn-install.sh` gagal → harus `curl -o openvpn-install.sh <url>` (huruf kecil `-o`).
3.  Script keluar _"The system does not have the TUN device available"_ → `/dev/net/tun` belum ada.
4.  `modprobe: command not found` → kmod tidak terinstall (normal di container).
5.  `mknod /dev/net/tun c 10 200` → "File exists" (device node ternyata sudah ada).
6.  Config error `local (2.6.14)` → baris `local` rusak (versi menempel), dihapus dari config.
7.  `Cannot pre-load keyfile (tc.key)` → key tls-crypt belum dibuat.
8.  **FINAL:** `Cannot ioctl TUNSETIFF tun: Operation not permitted` → container tidak punya akses TUN.

Langkah instalasi yang sudah dijalankan (rekap perintah)
--------------------------------------------------------

### 1\. Download installer

    curl -o openvpn-install.sh https://git.io/vpn
    chmod +x openvpn-install.sh

### 2\. Install OpenVPN

    apt update && apt install -y openvpn iproute2

### 3\. Jalankan installer (pilih SERVER)

    ./openvpn-install.sh

*   Protocol: **UDP** (1)
*   Port: **1194**
*   DNS: **Google** (2)
*   Nama client pertama: **bangandy**

### 4\. Perbaiki config (buang baris `local` rusak)

    cat > /etc/openvpn/server/server.conf <<'EOF'
    port 1194
    proto udp
    dev tun
    ca ca.crt
    cert server.crt
    key server.key
    dh dh.pem
    auth SHA512
    tls-crypt tc.key
    topology subnet
    server 10.8.0.0 255.255.255.0
    push "redirect-gateway def1 bypass-dhcp"
    ifconfig-pool-persist ipp.txt
    push "dhcp-option DNS 8.8.8.8"
    push "dhcp-option DNS 8.8.4.4"
    push "block-outside-dns"
    keepalive 10 120
    user nobody
    group nogroup
    persist-key
    persist-tun
    verb 3
    crl-verify crl.pem
    explicit-exit-notify
    EOF

### 5\. Generate key tls-crypt

    openvpn --genkey --secret /etc/openvpn/server/tc.key
    chmod 600 /etc/openvpn/server/tc.key

### 6\. Start server

    cd /etc/openvpn/server
    openvpn --config server.conf &

### 7\. Verifikasi

    ps aux | grep openvpn | grep -v grep
    ss -tulpn | grep 1194

Cara menjalankan yang benar
---------------------------

Restart container dengan flag kapabilitas TUN, lalu start ulang OpenVPN:

    docker run --cap-add SYS_ADMIN --cap-add NET_ADMIN --device /dev/net/tun -it <nama-image>

Setelah container naik dengan flag di atas (config & sertifikat sudah aman di `/etc/openvpn/server/`), tinggal start ulang:

    cd /etc/openvpn/server
    openvpn --config server.conf &
    ps aux | grep openvpn | grep -v grep
    ss -tulpn | grep 1194

### Alternatif: generate client .ovpn

Setelah server jalan, jalankan installer sekali lagi untuk membuat file client:

    ./openvpn-install.sh

Pilih "install client config" → pilih nama `bangandy` → file `.ovpn` tersimpan untuk dipakai di perangkat client.

Rekomendasi
-----------

1.  **Jangan jalankan OpenVPN di container tanpa flag TUN.** Restart container dengan `--cap-add SYS_ADMIN --cap-add NET_ADMIN --device /dev/net/tun`.
2.  `--privileged` hanya untuk testing cepat; untuk produksi pakai `--cap-add` + `--device` yang lebih terbatas (lebih aman).
3.  Kalau container produksi tidak boleh di-restart, jalankan OpenVPN di **host/VM terpisah**, bukan di dalam container.
4.  Kalau tujuan akhirnya VPN untuk diakses dari luar, perlu **port forwarding UDP 1194** di router/host ke IP server, plus `net.ipv4.ip_forward=1`.
5.  Container tanpa systemd (PID 1 bukan systemd): jangan pakai `systemctl`; start manual dengan `openvpn --config ... &`.