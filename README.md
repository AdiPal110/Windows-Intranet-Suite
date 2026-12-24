<div align="center">

# 🖥️ Windows Intranet Suite

### Your own private internet on a single Windows PC

*Wiki · Movies · Music · Comics · Translation · AI chat · Calls · Games, all over your LAN*

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2B-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Nginx](https://img.shields.io/badge/Proxy-Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Offline](https://img.shields.io/badge/Works-Offline-2EA44F?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-F1C40F?style=for-the-badge)

[**Services**](#-services) · [**How it works**](#-how-it-works) · [**Setup**](#-getting-started) · [**Security**](#-security) · [**Full guide**](version%202.0/Guide.md)

</div>

---

## ✨ Overview

Windows Intranet Suite turns a PC into a home server. Phones and computers on the same network can open friendly `.lan` addresses. Internet is needed only for the first setup.

## 🧰 Services

| Service | Powered by | Address | Port |
|---|---|---|---|
| 🔍 Home dashboard (LanScout) | `status_server.py` | `search.lan` | 5050 |
| 🎬 Movies and TV | Jellyfin | `jellyfin.lan` | 8096 |
| 📚 Offline wiki | Kiwix + ZIM files | `kiwix.lan` | 8088 |
| 🎵 Music | Navidrome | `navidrome.lan` | 8091 |
| 📖 Comics | Komga | `komga.lan` | 1111 |
| 🌐 Translation | LibreTranslate | `translate.lan` | 8081 |
| 🤖 AI chat | Ollama (`qwen2.5:0.5b`) + `Chatbot.py` | `dumbot.lan` | 1090 |
| 💾 File sharing | `local_file_server.py` | `drive.lan` | 8000 |
| 🕒 Server clock | `clock.py` | `clock.lan` | 1224 |
| 🕹️ Browser games | `lan game server.py` | `games.lan` | 7815 |

**Optional extras:** MiniSIPServer + Linphone (calls), Mumble (voice chat), Sunshine + Moonlight (remote desktop), Syncthing or Samba (file sync and sharing), YaCy (search).

---

## 🗺️ How It Works

```mermaid
flowchart LR
    D[📱 Device on LAN] -->|1. asks for name.lan| T[Technitium DNS]
    D -->|2. port 80| N[Nginx reverse proxy]
    N --> A[🎬 Media: Jellyfin, Navidrome, Komga]
    N --> B[📚 Kiwix and Translate]
    N --> C[🤖 Chatbot]
    N --> E[💾 Files, Clock, Games, Dashboard]
```

---

## 🚀 Getting Started

### Requirements

- Windows 10 (22H2 or newer)
- At least 8 GB RAM
- Python 3.13
- The services you want to run, installed separately

### 1. Clone and install

```bash
git clone https://github.com/AdiPal110/Windows-Intranet-Suite.git
cd Windows-Intranet-Suite
pip install flask requests psutil libretranslate
ollama pull qwen2.5:0.5b
```

### 2. Edit the paths

The scripts and `.bat` files contain paths from the author's PC, such as `B:\Wiki`, `B:\Navidrome` and `C:\Users\Aditya\...` icon paths. Change them to match yours.

### 3. Set up DNS and Nginx

1. In **Technitium DNS**, create a `lan` zone and point each name to your PC's IP.
2. Set your router or devices to use that PC as their DNS server.
3. Copy `nginx.conf` and the HTML files from `version 2.0/Nginx config & html files/` into Nginx (`conf` and `html` folders).
4. Start Nginx.

### 4. Start the services

```bash
cd "version 2.0"
python status_server/status_server.py
python local_file_server.py
python Chatbot.py
```

Start the others the same way, then open `http://search.lan`.

---

## 📁 Project Layout

| Path | Contents |
|---|---|
| `version 2.0/` | **Latest scripts, Nginx config and setup guide** |
| Root folder | Earlier scripts, `.exe` builds and start-up `.bat` files |
| `icons/` | App icons |
| `Offline_Server_Setup_Guide.pdf` | Printable setup guide |

To build your own `.exe`, see `version 2.0/exe converting.txt`.

---

## 🔒 Security

> [!CAUTION]
> Use this only on a **trusted home network**. Do not port-forward it to the internet.
> - The file server's default login is `admin` / `password`. **Change `AUTH_PASSWORD`** in `local_file_server.py`.
> - The login protects delete and rename. Other actions are not protected by it.
> - Traffic is plain HTTP, so it is not encrypted.

---

## 🤝 Contributing

Issues and pull requests are welcome.

## 📄 License

Released under the [MIT License](LICENSE).

<div align="center">

**Built by [AdiPal110](https://github.com/AdiPal110)** · ⭐ *Star the repo if it helps you!*

</div>
