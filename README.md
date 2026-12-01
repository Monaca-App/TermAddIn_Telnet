<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# TermAddIn_Telnet - Telnet / TCP ソケット通信エクステンション

👉 [← TermAddIn 統合本体に戻る](https://github.com/Monaca-App/TermAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-TermAddIn%20Extension-orange.svg)]()
[![License](https://img.shields.io/badge/License-TermAddIn__Telnet%20License-blue.svg)]()

## 📖 概要

**TermAddIn_Telnet** は、Excel 総合通信アドイン **TermAddIn** 上で動作する **Telnet (RFC 854) / Raw TCP ソケット通信専用エクステンション（機能ドメイン単一 DLL・IPv4 / IPv6 デュアルスタック標準対応）** です。

ネットワーク機器（ルーター、L2/L3 スイッチ、ファイアウォール）、Linux / UNIX サーバー、組込みネットワークボード、Ethernet 接続型電子計測器や各種スマートデバイスとの対話的コマンド制御・設定自動バックアップ・ログ収集を Excel ワークシート上から完全自動化します。

VBA マクロを一切記述することなく、 **標準の `.xlsx`（マクロ無効ブック）形式のままで TCP 接続、NVT ネゴシエーション、プロンプト自動待機、外部設定ファイルの一括流し込み、受信ログのセル自動展開** が安全に実行できます。

> [!NOTE]
> **利用前提とライセンス体系**  
> 本エクステンションは [TermAddIn 本体](https://github.com/Monaca-App/TermAddIn) 上で動作します。  
> TermAddIn ではプロトコル毎に個別ライセンスを設ける体系を採用しており、本機能のご利用には **`TermAddIn_Telnet` 個別ライセンス（一括 ¥32,000 / 月額 ¥3,000 / 週額 ¥1,000・税別）** が適用されます（ライセンス未配置・無効時は、Excel アドイン（`TermAddIn`）・`Term.exe` 単体起動ともに 10 分間の期間限定版として動作します）。

---

## ✨ 主な機能・特徴

1. **RFC 854 準拠の標準 Telnet と Raw TCP ソケットの完全両立**
   * 標準の Telnet 通信（ポート 23 等）に加え、任意のポート番号を指定した Raw TCP ソケット通信をシームレスにサポート。
2. **NVT ネゴシエーション＆バイナリ透過の動的切替 (`Telnet_Mode`)**
   * Telnet NVT（Network Virtual Terminal）制御シーケンス（IAC: `0xFF`）の自動フィルタリングおよびネゴシエーション応答に対応。`NvtFilter` を `OFF` に設定することで、制御コードを含む任意のバイナリフレームを透過送受信可能。
3. **プロンプト自動待機 ＆ タイムアウト分岐 (`Telnet_WaitPrompt`)**
   * 接続先ホストからのログインプロンプト（`"login:"`, `"Password:"`）やシェルプロンプト（`">"`, `"#"`, `"$"` 等）を非同期待機。指定タイムアウト（ミリ秒）到達時の自動ラベルジャンプ機能により、堅牢な対話シーケンスを実現。
4. **外部設定スクリプトの一括送信 (`Telnet_SendFile`)**
   * ネットワーク機器のコンフィグファイルや初期化スクリプトを読み込み、行単位で指定ミリ秒ウェイトを挟みながら確実・迅速に一括送信。
5. **Excel 32bit / 64bit 完全動作マトリクス ＆ 仮想サーバーテスト連携**
   * .NET Framework 標準のマネージドソケット基盤（`System.Net.Sockets`）を採用しており、Excel 32bit 版および 64bit 版の双方で制限なく完全動作。また **[TermEmulator](https://github.com/Monaca-App/TermEmulator)** の Telnet 仮想サーバーや **[c2c](https://github.com/Monaca-App/c2c)** の TCP プロキシ中継と直結して実機なし検証も可能。

---

## 🖥️ GUI 画面の構成と操作方法

TermAddIn メイン画面の **[通信モード(M)]** で **$(System.Collections.Hashtable.Mode)** を選択し、 **[通信ポート(C)] ➔ [プロパティ(P)]** を開くと、本エクステンション専用の **「TELNET」タブ** が表示されます。

![TermAddIn_Telnet 通信設定画面](https://github.com/Monaca-App/TermAddIn/raw/main/Manual/Telnet/images/term_properties_telnet.svg)

* **TELNET 接続設定**: 接続先ホスト / IP アドレス（IPv4 / IPv6 対応、ローカル検証時は `127.0.0.1` / `::1`）とポート番号（既定 `23`、`[標準 (23)]` ボタン付）を設定します。
* **通信パラメータ設定 / 設定概要**: 接続タイムアウト（秒）、送信改行コード（`CRLF` / `CR` / `LF`）、ローカルエコー有効チェックを設定し、下部の設定概要で最終接続先を確認して `[OK]` で保存します。
* **詳細マニュアル**: 各設定項目の詳細および TermEmulator 仮想機器連携手順は、 **[Telnet アドイン取扱説明書](https://github.com/Monaca-App/TermAddIn/blob/main/Manual/Telnet/Telnet取扱説明書.Md)** を参照してください。

---
## 🔌 提供コマンド一覧（全 6 コマンド）

各コマンドの詳細な構文・パラメータ仕様・記述例は、以下の個別リファレンスをご参照ください。

| コマンド名 | 構文概要 | 主な役割・用途 | 詳細マニュアル |
| :--- | :--- | :--- | :---: |
| **`Telnet_Open`** | `Telnet_Open, "[HostIp]", "[Port]", "[TimeoutMs]"` | 設定された接続先ホスト（IP/ポート）へ TCP/Telnet 接続を開設（0〜3 引数） | [詳細説明](https://github.com/Monaca-App/TermAddIn/blob/main/Manual/Telnet/Telnet_Open.Md) |
| **`Telnet_Close`** | `Telnet_Close` | オープン中の Telnet/TCP セッションを安全に切断・リソース解放 | [詳細説明](https://github.com/Monaca-App/TermAddIn/blob/main/Manual/Telnet/Telnet_Close.Md) |
| **`Telnet_Mode`** | `Telnet_Mode, "[TxDelimiter]", "[DataMode]", "[NvtFilter]"` | 送信改行、データモード（ASCII/BIN）、NVT フィルタ（ON/OFF）の動的変更 | [詳細説明](https://github.com/Monaca-App/TermAddIn/blob/main/Manual/Telnet/Telnet_Mode.Md) |
| **`Telnet_Send`** | `Telnet_Send, "[送信文字列/ファイルパス]", "[モード]", "[改行/エラー格納先]"` | コマンド電文または外部ファイルの送信 | [詳細説明](https://github.com/Monaca-App/TermAddIn/blob/main/Manual/Telnet/Telnet_Send.Md) |
| **`Telnet_SendFile`** | `Telnet_SendFile, "<ファイルパス>", "[行間待機/ウェイトms]", "[送信前エラークリア]"` | 外部テキストファイル（コンフィグ等）を行単位で順次送信（1〜3 引数） | [詳細説明](https://github.com/Monaca-App/TermAddIn/blob/main/Manual/Telnet/Telnet_SendFile.Md) |
| **`Telnet_WaitPrompt`** | `Telnet_WaitPrompt, "[プロンプト]", "[タイムアウトms]", "[タイムアウト時ジャンプ先]"` | 応答プロンプト文字列の受信待機および分岐処理 | [詳細説明](https://github.com/Monaca-App/TermAddIn/blob/main/Manual/Telnet/Telnet_WaitPrompt.Md) |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須アドイン** | [TermAddIn](https://github.com/Monaca-App/TermAddIn) (Excel VSTO アドイン) |
| **ランタイム** | .NET Framework 4.8 / Visual Studio 2010 Tools for Office Runtime |
| **インターフェース** | Ethernet (10BASE-T / 100BASE-TX / 1000BASE-T), Wi-Fi 等の TCP/IP ネットワーク回線（IPv4 / IPv6 デュアルスタック対応：`::1`, `[::1]`, `fe80::1%12` 等） |
| **対応プロトコル** | Telnet (RFC 854), Raw TCP ソケット |
| **対象機器** | ネットワーク機器（ルーター、スイッチ）、Linux/UNIX サーバー、組込みボード、LAN 対応計測器 |

---

## 🚀 インストール手順

<a href="https://github.com/Monaca-App/TermAddIn_Telnet/raw/main/Setup/TermAddIn_Telnet_Setup.zip">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`TermAddIn_Telnet_Setup.zip`](https://github.com/Monaca-App/TermAddIn_Telnet/raw/main/Setup/TermAddIn_Telnet_Setup.zip)）が直接ダウンロードされます。展開後、`TermAnalysis.Telnet\setup.exe`（または `TermAnalysis.Telnet.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[TermAddIn 本体](https://github.com/Monaca-App/TermAddIn)** （`Term.Setup` および `TermAddIn.Setup`）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/TermAddIn_Telnet_Setup.zip`](https://github.com/Monaca-App/TermAddIn_Telnet/raw/main/Setup/TermAddIn_Telnet_Setup.zip)（収録内容: `TermAnalysis.Telnet/setup.exe`, `TermAnalysis.Telnet/TermAnalysis.Telnet.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **Term** をすべて終了します。
2. ダウンロードした **`TermAddIn_Telnet_Setup.zip`** を展開し、 **`TermAnalysis.Telnet/`** フォルダ内の **`setup.exe`** （または **`TermAnalysis.Telnet.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。
   * ※ 拡張 DLL は共通インストール先（`C:\Program Files (x86)\Monaca_App_Store\Monaca Common\`）へ配置され、サンプル資材が `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\Telnet\` へ導入されます。
3. インストール完了後、Excel（または `Term.exe`）を起動し、メイン画面の **`[通信モード]`** メニューから **`TELNET`** が選択できることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」（または「コントロールパネル」の「プログラムと機能」）から **`TermAnalysis.Telnet.Setup`** を選択してアンインストールしてください。

---

## 🔰 シーケンス記述例・同梱サンプル資材（`Sample/Telnet/`）

Excel シート上での典型的な Telnet ログイン・コマンド実行シーケンスの構成例です。

```csv
; 1. Telnet 接続（改行: CRLF、ASCII、NVT フィルタ有効）
,SEQUENCE, 010, Telnet_Mode, "TXCRLF", "ASCII", "ON"
,SEQUENCE, 020, Telnet_Open
; 2. ログインプロンプト "login:" を最大 10000ms 待機
,SEQUENCE, 030, Telnet_WaitPrompt, "login:", 10000, #ERROR#
,SEQUENCE, 040, Telnet_Send, "admin"
; 3. パスワードプロンプト "Password:" を最大 5000ms 待機
,SEQUENCE, 050, Telnet_WaitPrompt, "Password:", 5000, #ERROR#
,SEQUENCE, 060, Telnet_Send, "secret123"
; 4. シェルプロンプト ">" を待機
,SEQUENCE, 070, Telnet_WaitPrompt, ">", 5000, #ERROR#
; 5. バージョン情報取得コマンド送信
,SEQUENCE, 080, Telnet_Send, "show version"
,SEQUENCE, 090, Telnet_WaitPrompt, ">", 5000, #ERROR#
; 6. セッションを切断して正常終了
,SEQUENCE, 100, Telnet_Close
,SEQUENCE, 110, Exit
; エラー処理ブロック
,SEQUENCE, #ERROR#, Msg_Box, "Telnet 通信でタイムアウトが発生しました。"
,SEQUENCE, 120, Telnet_Close
,SEQUENCE, 130, Exit
```

### 同梱サンプル資材（マクロ・Excel ブック・TermEmulator プロファイル・スクリプト・AI自動生成プロンプト）
Telnet / Raw TCP ソケット通信の全 6 コマンド（接続モード・NVT フィルタ設定、ログイン認証、エコー除去データ抽出、任意コマンド送受信、外部スクリプト一括送信、切断）に対応した動作確認用マクロスクリプト（CSV）、実行用 Excel ブック（`.xlsx`）、`TermEmulator` 仮想機器プロファイル（`.temu.xml`）、初期化スクリプト、および AI 自動生成プロンプトが **`Sample/Telnet/`** に収録されています（インストール時には `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\Telnet\` へ配置され、デスクトップの `Monaca\Sample` ショートカットから参照できます）。

* **[`Sample/Telnet/Telnet.csv`](./Sample/Telnet/Telnet.csv)**: Telnet / TCP ソケット対話通信制御 汎用マクロスクリプトサンプル
* **[`Sample/Telnet/Telnet.xlsx`](./Sample/Telnet/Telnet.xlsx)**: Telnet / TCP ソケット対話通信 実行用 Excel サンプルブック（`Sheet1`＋`使い方`）
* **[`Sample/Telnet/Telnet.temu.xml`](./Sample/Telnet/Telnet.temu.xml)**: Telnet サーバー `TermEmulator` 仮想機器プロファイル（`127.0.0.1:2323`）
* **[`Sample/Telnet/scripts/device_setup.txt`](./Sample/Telnet/scripts/device_setup.txt)**: `TELNET_SCRIPT_SEND`（`Telnet_SendFile`）用 初期化コマンドスクリプトサンプル
* **[`Sample/Telnet/Telnet_prompt.md`](./Sample/Telnet/Telnet_prompt.md)**: Telnet / TCP ソケット通信用マクロスクリプト AI 自動生成プロンプト

---

## 💳 ライセンス・購入プラン（TermAddIn_Telnet）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`TermAddIn`）・`Term.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥32,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=telnet) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥3,000** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=telnet) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥1,000** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=telnet) |

* ※ **ライセンスファイル名**: `TermAddIn_Telnet.License`
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\TermAddIn_Telnet.License`（デスクトップ上の `Monaca` フォルダ内の `License` フォルダへ配置。フォルダが無い場合は新規作成してください。従来の `%USERPROFILE%\Desktop\Monaca\` 直下でも互換認識されます）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **親プロジェクト**: [TermAddIn](https://github.com/Monaca-App/TermAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: 不具合報告や機能要望は、GitHub の Issue までお気軽にお寄せください。
