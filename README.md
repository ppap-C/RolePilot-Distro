# RolePilot 配布用リポジトリ

Dalamud プラグイン **RolePilot** のテスト配布用カスタムリポジトリです。

## カスタムリポジトリ URL

https://raw.githubusercontent.com/ppap-C/RolePilot-Distro/main/pluginmaster.json

## 導入手順

1. ゲーム内で `/xlsettings` を開く
2. 「試験的 (Experimental)」タブの **Custom Plugin Repositories** に上記 URL を追加して保存
3. `/xlplugins` を開き、**RolePilot** を検索してインストール
4. 既に Dev 版の RolePilot を登録している場合は、二重ロードを防ぐため Dev 版を無効化してからインストールしてください

## 配布内容

- 最新バージョン: v0.8.0.0（完全ガイド表示は絶コンテンツ中のみ表示: フェーズ/残り時間・ヒント・LB タイミング・次の詠唱・少し先の立ち位置予告を HUD にまとめて表示。非絶では通常のロール別マーカー・矢印のみ。自動移動は既定 OFF・ON/OFF 切替可）
- 配布 zip: `RolePilot-0.8.0.0.zip`（RolePilot.dll / RolePilot.deps.json / RolePilot.json / data\ultimates）
- 更新時は `/xlplugins` の更新、またはプラグインの再インストールで反映できます
- ソースコードは非公開リポジトリ (ppap-C/rolepilot) で管理しています