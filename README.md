# Hakobune for Linux

iPhone・iPad・Mac・Windows の Hakobune から、文・写真・動画・ファイルを Linux のパソコンや Raspberry Pi へ送る・受け取るためのアプリです。同じ家の Wi-Fi の中で、機械どうしが直接やり取りします（途中のサーバーには置きません）。

[English below](#english)

## ダウンロード

[Releases](https://github.com/Aynyan2828/hakobune-linux/releases/latest) から、お使いの機械に合う 1 つを選んでください（無料）。

| ファイル | 向いている機械 |
|---|---|
| `hakobune_<版>_arm64.deb` | Raspberry Pi（64 ビットの Raspberry Pi OS）など |
| `hakobune_<版>_amd64.deb` | Ubuntu・Debian などのふつうのパソコン |
| `Hakobune-<版>-x86_64.flatpak` | Bazzite・Steam Deck・Fedora などのふつうのパソコン |

入れ方・つなぎ方・使い方は案内ページをご覧ください：
https://bcnofne.com/hakobune/linux/

ダウンロードしたファイルが壊れていないかは、リリースに付いている `SHA256SUMS.txt` と見比べて確かめられます（`sha256sum -c SHA256SUMS.txt --ignore-missing`）。

## このリポジトリについて

ここはできあがったアプリを配るための場所です。アプリの元のコードは置いていません。

- 利用条件：[LICENSE.txt](LICENSE.txt)
- 使っているオープンソースの部品と許諾文：[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)
- プライバシーポリシー：https://bcnofne.com/hakobune/privacy/
- お問い合わせ：support@bcnofne.com

---

## English

Hakobune for Linux lets you send and receive text, photos, videos, and files between Linux PCs or a Raspberry Pi and Hakobune on iPhone, iPad, Mac, and Windows. Devices talk directly to each other on your home Wi-Fi (nothing is stored on a server in between).

### Download

Pick the one that fits your machine from [Releases](https://github.com/Aynyan2828/hakobune-linux/releases/latest) (free).

| File | For |
|---|---|
| `hakobune_<version>_arm64.deb` | Raspberry Pi (64-bit Raspberry Pi OS) and similar |
| `hakobune_<version>_amd64.deb` | Regular PCs with Ubuntu, Debian, and similar |
| `Hakobune-<version>-x86_64.flatpak` | Regular PCs with Bazzite, Steam Deck, Fedora, and similar |

For how to install, connect, and use it, see the guide:
https://bcnofne.com/hakobune/linux/#en

You can check that a download is intact against `SHA256SUMS.txt` in the release (`sha256sum -c SHA256SUMS.txt --ignore-missing`).

### About this repository

This repository is for distributing the finished app. The app's source code is not published here.

- Terms of Use: [LICENSE.txt](LICENSE.txt)
- Open-source components and their licenses: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)
- Privacy Policy: https://bcnofne.com/hakobune/privacy/
- Contact: support@bcnofne.com
