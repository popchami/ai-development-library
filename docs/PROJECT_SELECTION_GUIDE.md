# Project Selection Guide

このドキュメントは、新しいプロジェクトの種類を判定するためのガイドです。

AIはこの分類を使って、必要なテンプレートを選びます。

---

## 1. Purpose

プロジェクト開始時に、どの種類のプロジェクトなのかを明確にし、必要な仕様書セットを選びやすくすることが目的です。

---

## 2. Project Types

| Type | Description | Examples |
|---|---|---|
| Mobile App | スマホアプリ | Flutter, React Native |
| Web Service | Web上で利用するサービス | SaaS, 管理画面 |
| Game | ゲーム | 2D, 3D, パズル, TD |
| AI Tool | AIを使ったツール | 画像生成補助, プロンプト管理 |
| Backend API | APIサーバー | REST API, GraphQL |
| CLI Tool | コマンドラインツール | 自動化スクリプト |
| Library | 他プロジェクトから使う部品 | SDK, Package |
| Documentation Project | ドキュメント中心 | テンプレート集, ガイド |

---

## 3. Classification Questions

新しいプロジェクトを分類する時は、以下を確認します。

1. ユーザー画面があるか
2. データ保存が必要か
3. 外部通信があるか
4. リリース対象はどこか
5. 個人利用か公開利用か
6. AI機能が中心か補助か
7. 継続運用が必要か

---

## 4. Type Decision

| Answer | Likely Type |
|---|---|
| スマホで使う | Mobile App |
| ブラウザで使う | Web Service |
| 遊ぶことが目的 | Game |
| AI処理が中心 | AI Tool |
| 他アプリから呼ばれる | Backend API |
| ターミナルで使う | CLI Tool |
| 開発者向け部品 | Library |
| 仕様書や知識を管理する | Documentation Project |

---

## 5. Multiple Types

1つのプロジェクトが複数タイプに当てはまる場合があります。

例：

- AI機能付きスマホアプリ = Mobile App + AI Tool
- Web管理画面付きAPI = Web Service + Backend API
- オンラインゲーム = Game + Backend API

この場合、両方のテンプレートを組み合わせます。

---

## 6. AI Instructions

AIは以下を守ること。

- プロジェクト種類を決めつけない
- 複数タイプの可能性を考慮する
- 不明な場合は最小MVPセットを優先する
- 分類後は TEMPLATE_SELECTION_GUIDE.md を参照する
