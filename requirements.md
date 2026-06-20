# 人力飛行機向け .fit × 動画 同期可視化アプリ「Fitlayer Pro」 製品要件定義書

VIRB Edit後継として、人力飛行機チーム向けに .fit データと映像を同期可視化するクロスプラットフォームデスクトップアプリケーション。

---

## 1. 開発体制

本プロジェクトの開発は **Claude Code** を中心としたAI支援開発で進めます。

- **Claude Code**
  - 役割：Rustによる.fit解析エンジンの設計、FFmpegフィルタグラフの構築、React/TypeScriptによるUI実装、ユニットテスト生成、リファクタリングまで全工程を担当。
  - 対象範囲：`src-tauri/`（バックエンド）および `src/`（フロントエンド）全般。

---

## 2. 動作環境スペック

### 2.1 ターゲットOS

| OS | 最低 | 推奨 |
| :--- | :--- | :--- |
| **Windows** | 10 / 11 (64-bit) | Windows 11 |
| **macOS** | macOS 12 Monterey 以降 | macOS 14 Sonoma 以降 |

- macOS は **Apple Silicon (arm64) / Intel (x86_64) ユニバーサルバイナリ**で提供。
- Linux 対応は本フェーズではスコープ外。

### 2.2 ターゲットハードウェア

| 項目 | 最低動作環境 | 推奨環境 |
| :--- | :--- | :--- |
| **CPU** | Intel Core i3 第8世代以降 / Apple M1 | Intel Core i5-10300H 相当 / Apple M2以降 |
| **RAM** | 8.0 GB | 16.0 GB |
| **GPU** | DirectX 11 互換 / Apple GPU内蔵 | NVIDIA GeForce RTX 2060 / Apple GPU (M2以降) |
| **Storage** | SSD 500MB以上の空き容量 | 1TB以上のSSD |

---

## 3. 技術選定（Technology Stack）

- **フレームワーク**: Tauri v2 (Rust / React / Vite / TypeScript)
- **バックエンド**: Rust (Edition 2024)
  - .fit 解析：`fitparser` crate（Cycling Dynamics 拡張フィールドの対応を要検証、必要に応じて `fit-rust` 等にfallback）
- **動画エンジン**: FFmpeg 8.x（Sidecar形式でOS別バイナリを同梱）
  - `ffmpeg-x86_64-pc-windows-msvc.exe`
  - `ffmpeg-x86_64-apple-darwin`
  - `ffmpeg-aarch64-apple-darwin`
- **GPUエンコード自動検出**:
  - Windows: NVENC / AMF / QSV
  - macOS: VideoToolbox (`h264_videotoolbox` / `hevc_videotoolbox`)
- **レンダリング**: WGPU（DX12 / Metal を統一API） + Canvas API
- **地図**: MapLibre GL JS + OpenStreetMap タイル
- **CI/CD**: GitHub Actions マトリクスビルド
  - `windows-latest`（.msi 生成）
  - `macos-13`（Intel ビルド）
  - `macos-14`（Apple Silicon ビルド）
  - 最終的に `lipo` でユニバーサル .dmg にまとめる

---

## 4. 配布方式

GitHub Releases 経由での **未署名バイナリ配布**を採用。コード署名は本フェーズでは見送る。

### 4.1 配布物

- `HPA-VideoSync-X.Y.Z-windows-x64.msi`
- `HPA-VideoSync-X.Y.Z-macos-universal.dmg`（Intel + Apple Silicon）

### 4.2 ユーザー側回避手順（README必須記載）

- **Windows**: SmartScreen 警告 → 「詳細情報」 → 「実行」
- **macOS**: Gatekeeper 警告 → ターミナルで `xattr -cr /Applications/HPA-VideoSync.app` 実行、または システム設定 → プライバシーとセキュリティ → 「このまま開く」

---

## 5. 機能要件

### 5.1 データ解析・管理

- [ ] **.fit ファイル解析**：速度、心拍、パワー、ケイデンス、GPS、勾配の高精度抽出。
- [ ] **Garmin Rally 対応**：左右独立パワー、左右バランス、トルク効率、ペダリング滑らかさ、PCO、Power Phase 等の Cycling Dynamics 全項目。
- [ ] **マルチビデオ対応**：複数動画の自動連結および、対応する1つの .fit ファイルとの同期。
- [ ] **プロキシ編集**：低スペック機でもシークが遅延しないよう、低解像度プレビューを自動生成。
- [ ] **データ補間**：1Hz記録の .fit データを動画fpsに合わせて線形補間し、滑らかに表示。

### 5.2 編集インターフェース（VIRB Edit 互換 + 人力飛行機向け拡張）

- [ ] **3カラム・ダッシュボード**：素材管理、ライブプレビュー、オーバーレイ設定の直感的配置。
- [ ] **シンクロ・タイムライン**：動画フレームとGPS波形を並列表示し、ミリ秒単位でオフセット調整。
- [ ] **同期基準点指定UI**：「離陸瞬間」など任意のフレームを基準時刻として指定し、.fit との同期オフセットを決定するモード。
- [ ] **動的ゲージ**：速度計、高度グラフ、Gフォース、ミニマップ等のプリセット配置。
- [ ] **Cycling Dynamics 可視化**：左右パワーバランスの棒グラフ、PCO・Power Phase の円形可視化。
- [ ] **レイアウトプリセット切替**：
  - 「機内撮影」プリセット（VIRB Edit 互換、コーナーオーバーレイ中心）
  - 「地上撮影」プリセット（大画面のデータ可視化を主、映像は副）

### 5.3 出力

- [ ] **GPU加速エンコード**：NVENC / AMF / QSV / VideoToolbox を自動検知した高速書き出し。
- [ ] **透過オーバーレイ出力**：外部編集ソフト（Premiere、DaVinci Resolve等）向けの背景透過動画生成。

---

## 6. 非機能要件（応答速度と品質）

### 6.1 性能目標（3秒の壁）

- アプリの冷間起動：**3秒以内**
- 数時間分の .fit ファイル解析：**1秒以内**
- 同期設定のプレビュー反映：**0.1秒以内**
- 大容量4K動画の**インデックス作成**（キーフレーム抽出のみ）：**3秒以内**
- 大容量4K動画の**プロキシ生成**：別指標として動画長 × 0.5倍速以内を目標

### 6.2 配布物サイズ

- インストーラーサイズ：**100MB以下**を目標（FFmpeg sidecar 含む）
- macOS ユニバーサルバイナリは Intel/ARM 両アーキ含むため 150MB を許容上限とする。

### 6.3 堅牢性

- 低スペック機での動作時、GPU負荷を検知してエフェクトを自動簡略化。
- .fit ファイル破損時のグレースフルなエラー表示。

---

## 7. 開発ロードマップ

- **Phase 1: Core**
  - Rust での .fit パース（Rally 全フィールド対応含む）
  - FFmpeg による基礎合成のCLI版実装
  - Win / Mac 両OSでビルド可能な状態に
- **Phase 2: UI / Sync**
  - Tauri 上でのプレビューUIとタイムライン同期エンジン
  - 同期基準点指定UIの実装
- **Phase 3: Graphics**
  - WGPU を用いた動的ゲージレンダリング
  - Cycling Dynamics 可視化
  - レイアウトプリセット切替
- **Phase 4: Release**
  - GitHub Actions マトリクスビルドの整備
  - Windows .msi / macOS universal .dmg の自動生成・Releases公開
  - 未署名配布のためのインストール手順 README 整備
