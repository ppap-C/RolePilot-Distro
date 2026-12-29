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

- 最新バージョン: v0.6.0.0（タイムライン開始時のポジション選択・LB タイミング表示に対応）
- 配布 zip: `RolePilot-0.6.0.0.zip`（RolePilot.dll / RolePilot.deps.json / RolePilot.json / data\ultimates）
- 更新時は `/xlplugins` の更新、またはプラグインの再インストールで反映できます
- ソースコードは非公開リポジトリ (ppap-C/rolepilot) で管理しています