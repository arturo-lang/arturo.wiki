For Arturo **0.11.0** onward (see [#2789](https://github.com/arturo-lang/arturo/pull/2789) - for older versions: [#2041](https://github.com/arturo-lang/arturo/pull/2041)).

> **Standard**: needs glibc 2.38+ (on Linux). **Legacy**: glibc 2.28+ (&, with UI, WebKitGTK 4.0). **Musl**: fully static, no dependencies at all (but no UI).

| Distro/OS | Version | Arch | libc | Works | Recommended | Notes |
|---|:---:|:---:|:---:|:---:|:---:|:---|
| AlmaLinux | 10 | amd64, arm64 | glibc 2.39 | 🟢 | Standard | UI: `webkit2gtk4.1` |
| AlmaLinux | 9 | amd64, arm64 | glibc 2.34 | 🟢 | Legacy | UI: `webkit2gtk3` |
| AlmaLinux | 8 | amd64, arm64 | glibc 2.28 | 🟢 | Legacy | UI: `webkit2gtk3` |
| Alpine Linux | ~ (3.24) | amd64, arm64 | musl | 🟢 | Musl | ⚠️ No UI |
| Amazon Linux | 2023 | amd64, arm64 | glibc 2.34 | 🟢 | Legacy | ⚠️ No UI |
| Amazon Linux | 2 | amd64, arm64 | glibc 2.26 | 🟢 | Musl | ⚠️ No UI |
| Arch Linux | ~ | amd64 | glibc 2.44 | 🟢 | Standard | UI: `webkit2gtk-4.1` |
| CentOS (Stream) | 10 | amd64, arm64 | glibc 2.39 | 🟢 | Standard | UI: `webkit2gtk4.1` |
| CentOS (Stream) | 9 | amd64, arm64 | glibc 2.34 | 🟢 | Legacy | UI: `webkit2gtk3` |
| Debian | 13 | amd64, arm64 | glibc 2.41 | 🟢 | Standard | UI: `libwebkit2gtk-4.1-0` |
| Debian | 12 | amd64, arm64 | glibc 2.36 | 🟢 | Legacy | UI: `libwebkit2gtk-4.0-37` |
| Debian | 11 | amd64, arm64 | glibc 2.31 | 🟢 | Legacy | UI: `libwebkit2gtk-4.0-37` |
| Debian | 10 | amd64, arm64 | glibc 2.28 | 🟢 | Legacy | UI: `libwebkit2gtk-4.0-37` |
| Fedora | 45 | amd64, arm64 | glibc 2.44 | 🟢 | Standard | UI: `webkit2gtk4.1` |
| Fedora | 44 | amd64, arm64 | glibc 2.43 | 🟢 | Standard | UI: `webkit2gtk4.1` |
| FreeBSD | 15 | amd64 | FreeBSD libc | 🟢 | Standard | UI: `webkit2-gtk_41` |
| FreeBSD | 14 | amd64 | FreeBSD libc | 🟢 | Standard | UI: `webkit2-gtk_41` |
| macOS | 26 | arm64 | libSystem | 🟢 | Standard | — |
| macOS | 15 | amd64, arm64 | libSystem | 🟢 | Standard | — |
| NixOS (Nix) | ~ | amd64, arm64 | glibc (Nix) | 🟢 | Musl | ⚠️ No UI |
| openSUSE (Leap) | 16 | amd64, arm64 | glibc 2.40 | 🟢 | Standard | UI: `libwebkit2gtk-4_1-0` |
| openSUSE (Leap) | 15.6 | amd64, arm64 | glibc 2.38 | 🟢 | Standard | UI: `libwebkit2gtk-4_1-0` |
| Rocky Linux | 10 | amd64, arm64 | glibc 2.39 | 🟢 | Standard | UI: `webkit2gtk4.1` |
| Rocky Linux | 9 | amd64, arm64 | glibc 2.34 | 🟢 | Legacy | UI: `webkit2gtk3` |
| Rocky Linux | 8 | amd64, arm64 | glibc 2.28 | 🟢 | Legacy | UI: `webkit2gtk3` |
| Ubuntu | 26.10 | amd64 | glibc 2.44 | 🟢 | Standard | UI: `libwebkit2gtk-4.1-0` |
| Ubuntu | 26.04 | amd64, arm64 | glibc 2.43 | 🟢 | Standard | UI: `libwebkit2gtk-4.1-0` |
| Ubuntu | 24.04 | amd64, arm64 | glibc 2.39 | 🟢 | Standard | UI: `libwebkit2gtk-4.1-0` |
| Ubuntu | 22.04 | amd64, arm64 | glibc 2.35 | 🟢 | Legacy | UI: `libwebkit2gtk-4.0-37` |
| Ubuntu | 20.04 | amd64, arm64 | glibc 2.31 | 🟢 | Legacy | UI: `libwebkit2gtk-4.0-37` |
| Void Linux | ~ (glibc) | amd64, arm64 | glibc 2.41 | 🟢 | Standard | UI: `libwebkit2gtk41` |
| Void Linux | ~ (musl) | amd64, arm64 | musl | 🟢 | Musl | ⚠️ No UI |
| Windows | Server 2025 | amd64 | msvcrt | 🟢 | Standard | — |
| Windows | Server 2022 | amd64 | msvcrt | 🟢 | Standard | — |

> Linux on arm64 (and the distros only tested there): in containers, with the Distros workflow ([#2794](https://github.com/arturo-lang/arturo/pull/2794)).
>
> On Windows, everything is a system DLL. With UI, webview windows need the WebView2 Runtime: it comes with Windows 10/11 - on servers, not always (e.g. not on Server 2022).
