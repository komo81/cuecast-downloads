# CueCast downloads

CueCast Station runs on the computer that captures and processes your video. Pair it with a club in CueCast Cloud to manage tables, cameras, CueScore overlays and live broadcasts from a browser.

[Website](https://cuecast.freeward.dev/#downloads) · [CueCast Cloud](https://cuecast.freeward.dev/cloud) · [Contact](mailto:info@freeward.dev)

## Download CueCast Station

These links point to the [latest stable release](https://github.com/komo81/cuecast-downloads/releases/latest). For Linux, select the package for your exact distribution and version.

| Operating system | Architecture | Installer |
| --- | --- | --- |
| Windows 10 or 11 | x64 | [CueCast-Setup.exe](https://github.com/komo81/cuecast-downloads/releases/latest/download/CueCast-Setup.exe) |
| Raspberry Pi OS 13 Lite (Trixie), 64-bit | ARM64 | [cuecast-raspberry-pi-arm64.deb](https://github.com/komo81/cuecast-downloads/releases/latest/download/cuecast-raspberry-pi-arm64.deb) |
| Debian 11 (Bullseye) | x64 | [cuecast-debian-11-amd64.deb](https://github.com/komo81/cuecast-downloads/releases/latest/download/cuecast-debian-11-amd64.deb) |
| Debian 12 (Bookworm) | x64 | [cuecast-debian-12-amd64.deb](https://github.com/komo81/cuecast-downloads/releases/latest/download/cuecast-debian-12-amd64.deb) |
| Debian 13 (Trixie) | x64 | [cuecast-debian-13-amd64.deb](https://github.com/komo81/cuecast-downloads/releases/latest/download/cuecast-debian-13-amd64.deb) |
| Ubuntu 22.04 LTS (Jammy) | x64 | [cuecast-ubuntu-22.04-amd64.deb](https://github.com/komo81/cuecast-downloads/releases/latest/download/cuecast-ubuntu-22.04-amd64.deb) |
| Ubuntu 24.04 LTS (Noble) | x64 | [cuecast-ubuntu-24.04-amd64.deb](https://github.com/komo81/cuecast-downloads/releases/latest/download/cuecast-ubuntu-24.04-amd64.deb) |
| Ubuntu 26.04 LTS (Resolute) | x64 | [cuecast-ubuntu-26.04-amd64.deb](https://github.com/komo81/cuecast-downloads/releases/latest/download/cuecast-ubuntu-26.04-amd64.deb) |

## Install on Windows

1. Run `CueCast-Setup.exe` and approve the Windows administrator prompt. The installer is currently unsigned.
2. Choose the installation folder and local port. The defaults are `%ProgramData%\CueCast` and port `8787`. Keep your internet connection available so the installer can fetch and verify the required video components. Node.js is bundled.
3. When the station page opens, follow the pairing steps below. The **CueCast** shortcut opens the local station page again. The station service starts with Windows.

An alternative [Windows ZIP](https://github.com/komo81/cuecast-downloads/releases/latest/download/cuecast-windows-x64.zip) is also available. Extract it and run `Install.cmd`. The built-in updater uses the same ZIP.

## Install on Linux

On Raspberry Pi 4 or later, use Raspberry Pi Imager to install the 64-bit Lite edition of Raspberry Pi OS 13. On x64 PCs, use the DEB for your Debian or Ubuntu version.

Download the matching DEB from the table. In a terminal, open the download directory and run the following commands. The example uses Debian 13 x64. Replace the filename for your system.

```bash
sudo apt update
sudo apt install --no-install-recommends ./cuecast-debian-13-amd64.deb
```

APT installs the system dependencies and starts `cuecast.service`. Open [http://127.0.0.1:8787/](http://127.0.0.1:8787/) on the station or use `http://<station-ip>:8787/` from another device on the local network.

```bash
systemctl status cuecast.service
sudo journalctl -u cuecast.service -n 100 --no-pager
```

## Pair with CueCast Cloud

On the local station page, choose **Připojit ke klubu** (Connect to a club). Open CueCast Cloud from the link or scan the QR code, then sign in and choose your club. A club administrator can also enter the pairing code shown on the station page.

Use the local station page on a trusted network and keep its port off the public internet. Manage the paired station from CueCast Cloud.

## Updates and checksums

Club administrators can install updates from the station’s update dialog in CueCast Cloud. For a manual update, stop broadcasts and previews first. On Windows, run the new installer and select the existing installation folder. On Linux, install the new DEB for the same distribution. Routine updates preserve settings and pairing. Local data lives in the `data` folder of the Windows installation or in `/var/lib/cuecast` on Linux.

To verify a download, get [SHA256SUMS.txt](https://github.com/komo81/cuecast-downloads/releases/latest/download/SHA256SUMS.txt) from the same release as the installer and compare it with the output of one of these commands.

- Windows PowerShell — `Get-FileHash .\CueCast-Setup.exe -Algorithm SHA256`
- Linux — `sha256sum cuecast-debian-13-amd64.deb` (use the filename you downloaded)

## Stručný český návod

- Ve **Windows** stáhněte a spusťte `CueCast-Setup.exe`. Vyberte složku a port. Instalátor otevře stránku pro připojení stanice ke klubu.
- Pro **Raspberry Pi, Debian a Ubuntu** stáhněte odpovídající DEB z tabulky a nainstalujte jej přes APT podle příkladu výše. Stránku stanice otevřete na portu `8787` v místní síti.
- **Po spárování** nastavíte stoly, kamery a vysílání v [CueCast Cloudu](https://cuecast.freeward.dev/cloud). Aktualizace najdete u příslušné stanice.
