# block-ip

Blokir total satu IP di LAN dari Kali Linux (semua app + WARP Cloudflare).

## Syarat
- Kali Linux (root)
- Paket: `dsniff` (arpspoof), `iptables`, `iproute2`
- Satu interface WiFi yang support monitor/forward ke LAN (misal `wlan0`)

## Install

```bash
sudo apt update
sudo apt install -y dsniff iptables iproute2
git clone https://github.com/ikhsanhabiby/block-ip.git
cd ~/block-ip
chmod +x block-ip.sh
```

## Use
```bash
bash block-ip.sh
```
## Stop
```bash
ctrl+c
