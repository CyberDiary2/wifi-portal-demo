# wifi-portal-demo

A tiny, readable **captive-portal demonstration** for WiFi security-awareness teaching.
It stands up an **open WiFi access point** (`hostapd`), hands out DHCP + DNS so a joining
device auto-opens a sign-in page (`dnsmasq`), serves a **fake "free WiFi" portal** you
choose (`Flask`), and shows everything a victim submits on a local **`/admin`** page.

The whole point is a defensive lesson: **a WiFi sign-in page should never ask for your
account password.** This tool lets you show people, on your own gear, exactly how a fake
"free WiFi" page harvests what they type.

> ## ⚠️ Authorized, own-equipment use only
> Run this **only** on hardware you own, against devices you own, in an RF-isolated space.
> Operating a rogue access point that captures what other people type is **illegal** in
> most jurisdictions (in the US: the Computer Fraud and Abuse Act and the Wiretap Act).
> You are responsible for how you use it.
>
> **Keep portal templates FICTIONAL.** The included "Riverside Café" page is made up on
> purpose. Do **not** clone a real company's name, logo, or branding to capture real
> credentials — that is impersonation and crosses a legal and ethical line. A convincing
> *fictional* page teaches the identical lesson.
>
> This project is for education, authorized penetration testing, and security-awareness
> training. It intentionally ships only a harmless demo template.

## How it works

```
 device joins open AP ──► dnsmasq gives it an IP + points all DNS at 10.0.0.1
        │
        ▼
 OS captive-portal check (Android/Apple/Windows) ──► Flask redirects it to the portal
        │
        ▼
 victim sees the "free WiFi" sign-in page ──► submits email+password
        │
        ▼
 Flask records it ──► you watch it live at http://10.0.0.1/admin
```

No encryption is attacked. The target is the habit of tapping through WiFi login pages.

## Requirements

- Linux with a wireless adapter that supports **AP mode** (e.g. an Alfa AWUS036NHA /
  `ath9k_htc`). Check with: `iw list | grep -A12 "Supported interface modes"` (needs `* AP`).
- `hostapd`, `dnsmasq`, `iptables`, Python 3, and `flask`.

```bash
# Arch / Artix / BlackArch
sudo pacman -S hostapd dnsmasq iptables python python-flask iw
# (or: pip install -r requirements.txt)
```

## Usage

```bash
chmod +x run.sh
sudo ./run.sh -i wlan1 -s "Riverside Cafe Guest WiFi" -t riverside-cafe
```

- `-i` the wireless interface to use as the **access point** (your Alfa). **Required.**
- `-s` the **network name** to broadcast (anything you like).
- `-t` the **portal template** to serve (a folder under `templates/`).
- `-c` 2.4 GHz channel (default 6).

Then:
1. Join the open network on a device **you own**.
2. The sign-in page pops automatically.
3. Watch captures appear at **http://10.0.0.1/admin** (also logged to
   `captured/credentials.jsonl`).
4. `Ctrl-C` to stop — the script tears down the AP, DNS, and firewall rules and restores
   your interface.

Run just the web server (no AP, e.g. to preview/test on localhost):

```bash
python3 portal.py -t riverside-cafe -s "Demo WiFi" --host 127.0.0.1 --port 8080
# open http://127.0.0.1:8080/  and  http://127.0.0.1:8080/admin
```

## Make your own portal

Each portal is a folder under `templates/` containing an `index.html`. Copy the example
and edit it:

```bash
cp -r templates/riverside-cafe templates/my-portal
# edit templates/my-portal/index.html
sudo ./run.sh -i wlan1 -s "My Guest WiFi" -t my-portal
```

The only requirement: your form submits (POST) to **`/login`**. Any fields you include
(`email`, `password`, `room`, …) are captured and shown on `/admin`. **Keep the brand
fictional.**

## Viewing / clearing captures

- Live table: **`/admin`** (auto-refreshes every 5s).
- On disk: `captured/credentials.jsonl` (one JSON object per submission; git-ignored).
- "Clear all" button on `/admin`, or delete the file.

## Troubleshooting

**The portal doesn't auto-open after connecting.**
First confirm the server is reachable: on the connected device, browse to
**`http://10.0.0.1/`** (plain HTTP). If that shows the page, the AP/portal are fine and
only the auto-popup failed. Causes and fixes:

- **Port 53 taken by another resolver**: dnsmasq's DNS fails, so the device's captive
  probe never resolves to the portal. Find what holds it with `sudo ss -ltnp | grep ':53 '`
  and stop that service with your init — on **Artix**: `rc-service`/`sv`/`s6`/`dinitctl`
  (common holders: `dnscrypt-proxy`, `unbound`, `connman`, another `dnsmasq`); on systemd
  distros it's usually `systemd-resolved` (`sudo systemctl stop systemd-resolved`). `run.sh`
  warns if `:53` is busy.
- **The browser went to HTTPS.** The portal is HTTP-only, so there's no redirect for
  `https://`. Test with an HTTP URL like `http://neverssl.com`. `run.sh` redirects all
  client port-80 traffic to the portal, which is what triggers the OS captive check.
- **Phone cached "this network has internet."** Toggle WiFi off/on, or forget and rejoin
  the network, to force a fresh captive-portal check.

**No IP on the client / `dnsmasq failed`.** Another DNS/DHCP service is running. Stop it
(`systemd-resolved`, another `dnsmasq`) and re-run.

**`hostapd failed`.** The adapter likely doesn't support AP mode — check
`iw list | grep -A12 "Supported interface modes"` for `* AP`.

## Defenses (the actual takeaway)

- A WiFi sign-in page should **never ask for an account password**. If it does, leave.
- Don't reuse passwords; use a password manager (it won't autofill on a random portal).
- Turn off **auto-join** for open networks; prefer your phone hotspot or a VPN on
  untrusted WiFi.
- Defenders: a wireless IDS flags rogue/duplicate SSIDs and open twins of your network.

## License

MIT — see [LICENSE](LICENSE). Provided for lawful, authorized, educational use only; no
warranty. The author(s) are not responsible for misuse.
