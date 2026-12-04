<p align="center">
  <img src="https://tsumind.com/brand/tsumind-mark-256.png" alt="TsuMIND" width="128">
</p>

<h1 align="center">TsuMIND</h1>

<p align="center">
  Small, honest open-source tools - Windows first, then Android. Vietnamese-first, data stays on your device, installable with one command.<br>
  <sub>Phần mềm nhỏ, gọn, mã nguồn mở - tiếng Việt trước tiên, dữ liệu ở trên máy bạn, cài bằng một lệnh.</sub>
</p>

<p align="center">
  <a href="https://tsumind.com">tsumind.com</a> ·
  <a href="https://tsumind.com/apps">App directory</a> ·
  <a href="https://tsumind.com/docs">Docs</a> ·
  <a href="https://tsumind.com/security">Security</a> ·
  <a href="https://tsumind.com/ung-ho">Support the project</a>
</p>

## Install with one command

```powershell
# Windows (winget, then Scoop)
& ([scriptblock]::Create((irm https://tsumind.com/install.ps1))) <package>
```

```bash
# Linux (apt/dnf) and macOS (Homebrew) - releases already published
curl -fsSL https://tsumind.com/install.sh | sh -s -- <package>
```

Use `--list` (Windows: `-List`) to see what is available. The scripts only call your package manager; signing keys are
pinned by SHA-256 and each script publishes its own checksum ([install.ps1.sha256](https://tsumind.com/install.ps1.sha256),
[install.sh.sha256](https://tsumind.com/install.sh.sha256)) - read them before running.

## Projects

| Project | What it does | Platforms | Website |
| --- | --- | --- | --- |
| [TsuCwico](https://github.com/tsumind-org/tsucwico) | Deep Windows cleanup with a restore point before every run | Windows | [cwico.tsumind.com](https://cwico.tsumind.com) |
| [TsuSwico](https://github.com/tsumind-org/tsuswico) | Windows/Office licensing check and hardware inventory, offline | Windows | [swico.tsumind.com](https://swico.tsumind.com) |
| [TsuTramon](https://github.com/tsumind-org/tsutramon) | Network/CPU/RAM monitor on the Windows taskbar (fork of TrafficMonitor) | Windows | [tramon.tsumind.com](https://tramon.tsumind.com) |
| [TsuDisk](https://github.com/tsumind-org/tsudisk) | Safe Windows partition management: analyse, plan, extend drive C: | Windows | [disk.tsumind.com](https://disk.tsumind.com) |
| [TsuContact](https://github.com/tsumind-org/tsucontact) | CSV contacts to vCard (.vcf) with preview, fully offline | Windows | [tsumind.com/apps](https://tsumind.com/apps) |
| [TsuFiles](https://github.com/tsumind-org/tsufiles) | Offline file converter for 260+ formats (fork of Filee) | Windows · Linux · macOS | [files.tsumind.com](https://files.tsumind.com) |
| [Lotus Share](https://github.com/tsumind-org/lotus-share) | Share files and messages on the same Wi-Fi, end-to-end encrypted (fork of LocalSend) | Windows · Android · Linux · macOS | [lotus.tsumind.com](https://lotus.tsumind.com) |
| [Quly Thu Chi](https://github.com/tsumind-org/qulythuchi) | Income and expense tracking, end-to-end encrypted | Windows · Android | [qulythuchi.tsumind.com](https://qulythuchi.tsumind.com) |

Package infrastructure: [scoop-bucket](https://github.com/tsumind-org/scoop-bucket) ·
[homebrew-tap](https://github.com/tsumind-org/homebrew-tap) ·
[linux-packages](https://github.com/tsumind-org/linux-packages) (signed APT/RPM at `pkg.tsudev.com`). <!-- TMNC-EXCEPTION: pkg.tsumind.com chưa phục vụ (đo 04/12/2026), giữ host cũ tới khi linux-packages dựng xong (NAMING_CONVENTION 21.2) -->
Engineering rules shared by every repo: [tsumind-standards](https://github.com/tsumind-org/tsumind-standards).

## Contributing

Issues, translations and pull requests are welcome in every repository - see
[CONTRIBUTING](https://github.com/tsumind-org/.github/blob/main/CONTRIBUTING.md). Security reports go through
**private vulnerability reporting** on each repository's Security tab, never public issues.
