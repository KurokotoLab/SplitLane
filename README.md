# SplitLane

**Selective VPN routing for macOS.** Route only the traffic you choose — specific IPs, CIDRs, or domains — through your VPN, and leave everything else on your normal connection.

🌐 Website: `https://www.kurokoto.com/splitlane/` · 📥 [Download the latest release](https://github.com/KurokotoLab/SplitLane/releases/latest)

## Why SplitLane

Most VPN clients are all-or-nothing: once connected, *all* your traffic goes through the tunnel. SplitLane gives you per-destination control with a native Mac app:

- **Rules by IP, CIDR, or domain** — e.g. send only your office subnet or a specific service through the VPN
- **Automatic re-apply** — routes are restored automatically when the VPN reconnects
- **Safe by design** — your default gateway is preserved and restored; uninstalling cleanly removes everything
- **Native & lightweight** — SwiftUI app + a minimal privileged helper, no kernel extensions

## Requirements

- macOS 13 (Ventura) or later
- A VPN that creates a `ppp` or `utun` network interface (most L2TP, IKEv2, WireGuard, and OpenVPN clients)

## Install

1. Download `SplitLane.dmg` from the [latest release](https://github.com/KurokotoLab/SplitLane/releases/latest)
2. Open the DMG and drag **SplitLane** into **Applications**
3. On first launch, the app guides you through installing its helper. macOS will ask you to allow it under **System Settings > Login Items & Extensions** — this is the standard approval flow for background items
4. Add your first rule and connect your VPN

The app and disk image are Developer ID–signed and notarized by Apple. Updates are delivered in-app via Sparkle (you stay in control — automatic checks are opt-in).

## Pricing

SplitLane is a one-time purchase with a free trial mode (up to 3 rules, no time limit). See `https://www.kurokoto.com/splitlane/#pricing` for current pricing. License keys work on your Macs without subscriptions.

## Uninstall

Settings > Helper > Uninstall removes the helper, all applied routes, and the helper's own state. Then drag the app to the Trash. Nothing is left behind.

## Support

- FAQ & documentation: `https://www.kurokoto.com/splitlane/guide/`
- Issues & questions: `https://github.com/KurokotoLab/SplitLane/issues`
- When reporting a problem, please attach a diagnostics report (Diagnostics > Export Report — it's masked and in English)

---

## 日本語

**SplitLane は macOS 用の選択型VPNルーティングアプリです。** 指定したIP・CIDR・ドメイン宛の通信だけをVPNに流し、それ以外は通常回線のまま使えます。

- ルールはIP/CIDR/ドメインで指定、VPN再接続時は自動で再適用
- デフォルトゲートウェイは保全・復元され、アンインストールで完全に元へ戻ります
- 対応: macOS 13以降、`ppp`/`utun` 系インターフェースを作るVPN(L2TP、IKEv2、WireGuard等の多く)

**インストール**: [最新リリース](https://github.com/KurokotoLab/SplitLane/releases/latest)から `SplitLane.dmg` をダウンロード → アプリケーションへドラッグ → 初回起動時の案内に従い、「システム設定 > ログイン項目と機能拡張」でヘルパーを許可してください。

価格・FAQ・サポートは `https://www.kurokoto.com/ja/splitlane/` をご覧ください。試用モード(ルール3件まで・期限なし)で購入前にお試しいただけます。

---

<sub>This repository hosts releases and documentation only. © Yuji Kuroko (Kurokoto Lab)</sub>
