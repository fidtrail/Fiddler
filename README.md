# Fiddler 6.0.20262 Download for Windows (x64)

![version](https://img.shields.io/badge/version-6.0.20262-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-4.34_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

Fiddler Classic is a free web debugging proxy for Windows: it captures HTTP and HTTPS traffic from any browser or app, shows each request and response, and lets you edit them before they reach the server.

<p align="center">
  <a href="https://github.com/fidhook/Fiddler/releases/tag/6.0.20262" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-Fiddler_6.0.20262_%C2%B7_4.34_MB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download Fiddler">
  </a>
</p>

| Version | OS | License | Size | SHA-256 |
|---|---|---|---|---|
| 6.0.20262 | Windows 10 / 11 (x64) | Free, individual non-commercial use | 4.34 MB | Published in the release assets (`SHA256SUMS.txt`) |

## Key Features

Fiddler registers itself as a local proxy on port 8888. Point a browser, an app or the whole Windows proxy setting at `127.0.0.1:8888`, and every request passes through the session list: method, URL, status, headers, body, timing. HTTPS works after Fiddler generates a root certificate and you trust it, which turns encrypted traffic into readable text for the machine that installed it.

The session list is the core, but the tools around it do the real work:

| Tool | What it is for |
|---|---|
| Composer | Build a request by hand and replay it |
| AutoResponder | Return a local file or a saved response instead of the server's answer |
| Breakpoints | Pause a request or response, edit it, continue |
| Filters | Show only the hosts, status codes or content types you care about |
| Timeline | See where the time goes across parallel requests |
| FiddlerScript | Automate changes with JScript.NET |
| Statistics | Compare page weight and request counts between runs |

Sessions can be saved as `.saz` archives and reopened later, which makes Fiddler usable for bug reports: capture, save, attach. The same archive can be replayed against a staging build.

Two modes matter in practice:

- **Local capture.** Browser and desktop apps on the same machine, no extra setup beyond the proxy and the certificate.
- **Remote capture.** Enable *Allow remote computers to connect*, open port 8888 on the firewall, and point a phone or a test VM at the workstation's address.

## Works with

| | |
|---|---|
| OS | Windows 10, Windows 11 |
| Architecture | x64 (32-bit build still installs on x64 systems) |
| Runtime | .NET Framework 4.6.2 or newer |
| RAM | 2 GB free for large captures |
| Disk | ~100 MB for the app, more for saved sessions |
| Network | Local proxy on port 8888; outbound access to the target hosts |
| Browsers | Edge, Chrome, Firefox, and any app that honours the system proxy |
| Rights | User install by default; administrator for the certificate store and remote connections |

## Install

1. Save `FiddlerSetup.exe` and run it. The installer is per-user by default and does not need a reboot.
2. Launch Fiddler and confirm that **Capturing** is on in the toolbar.
3. Open **Tools → Options → HTTPS**, tick **Capture HTTPS CONNECTs** and **Decrypt HTTPS traffic**, then accept the certificate prompt.
4. Browse to any HTTP site and check that sessions appear in the list.
5. For remote devices, open **Tools → Options → Connections**, enable remote connections, and allow port 8888 through Windows Firewall.

Fiddler Classic is free for individual, non-commercial use. Team and commercial workflows belong to Fiddler Everywhere, a separate paid product with its own installer and licence.

## Silent install

```cmd
FiddlerSetup.exe /S
```

The switch installs without prompts into the per-user location. For a machine-wide image, install once under the build account and copy the installation folder into the golden image; Fiddler stores its settings under `%USERPROFILE%\Documents\Fiddler2`, so each user starts with a clean configuration.

To remove it silently:

```cmd
"%LOCALAPPDATA%\Programs\Fiddler\Fiddler.exe" --uninstall
```

## Verify the download

```powershell
Get-FileHash .\FiddlerSetup.exe -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` from the release assets. The installer is a small bootstrapper; if the hash matches but the app fails to start, the problem is usually the .NET Framework version, not the file.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No sessions appear | System proxy not pointing at Fiddler | Enable **Capture Traffic** and check Windows proxy settings |
| HTTPS shows only CONNECT | Decryption disabled or certificate not trusted | Tools → Options → HTTPS → Decrypt HTTPS traffic |
| Browser shows certificate warnings | Root certificate missing from the store | Reset certificates in the HTTPS tab, then re-trust |
| 502 responses | Upstream proxy set twice | Clear the upstream proxy under Gateway settings |
| Remote device cannot connect | Firewall blocks 8888 | Allow inbound TCP 8888 and enable remote connections |
| Fiddler slows to a crawl | Huge sessions or verbose logging | Clear the session list, disable verbose logging, filter hosts |

## FAQ

**Is Fiddler Classic free?**
Yes, for individual and non-commercial use. Commercial and team use is covered by Fiddler Everywhere, which is licensed separately.

**Does it decrypt HTTPS?**
Yes, after you trust its root certificate. The certificate is generated locally on first run and can be removed from the Windows certificate store at any time.

**Can it capture traffic from a phone?**
Yes. Enable remote connections, set the phone's Wi-Fi proxy to the workstation's IP and port 8888, then install the Fiddler certificate on the phone.

**What is the difference between Classic and Everywhere?**
Classic is the original Windows-only free tool. Everywhere is a cross-platform commercial product with a modern UI, team features and support.

Run the installer, trust the certificate, and watch the first request appear in the session list.
