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
git add .
git commit -m "new banner, keep full interactive flow"
git push
```

## Use
```bash
sudo bash block-ip.sh 192.168.xxx wlan0
```
## Stop
```bash
sudo pkill arpspoof
sudo iptables -F FORWARD
sudo iptables -P FORWARD ACCEPT
