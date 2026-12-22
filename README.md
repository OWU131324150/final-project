# よりみち日和 PLUS — AI週末旅プランナー

## 最終課題の提出情報

- 作品名：よりみち日和 PLUS — AI週末旅プランナー
- 公開URL：https://yorimichi-final.onrender.com/final.html
- ソースコード：https://github.com/OWU131324150/final-project
- 中間課題：https://generic-webapi-kc53.onrender.com/tabi.html

## 作品概要

行き先・日数・予算・旅の気分・同行者・移動手段・出発地などを入力し、OpenAI APIとウェブ検索を利用する旅程プランナーです。生成結果は旅のしおりとして確認できます。

## 中間課題から追加・改善した機能

- 予算の概算合計、残額・超過額の自動計算
- 日別スポット費用の棒グラフ
- Googleマップでスポット検索
- 旅程のブラウザ内保存、テキスト出力、印刷・PDF保存
- 持ち物チェックリスト
- 薄いピンクのデザインとスマートフォン対応
- APIキーなしでも利用できるサンプル旅程

## 使い方

1. 公開URLを開く。
2. 旅の条件を入力し、AIで旅程をつくるを押す。AI生成にはサーバー側で有効なAPIキーが必要です。
3. 旅程や費用を確認する。サンプル旅程でも画面機能を体験できます。
4. 必要に応じて旅程を保存・印刷する。

## 実装

- public/final.html：HTML・CSS・JavaScriptで構築した最終課題画面
- server.js：Node.js / ExpressによるAPI
- itinerary-prompt.md：旅程生成用のプロンプト

ローカル起動：`npm install` → `npm start` → `http://localhost:8080/final.html`

Render：Node / main / build command `npm install` / start command `npm start`。実際のAI生成には環境変数 `OPENAI_API_KEY` を設定します。秘密のAPIキーはGitHubに含めないでください。

## ライセンス・ベース教材

中間課題をテンプレートとして複製し、元リポジトリのコードを活用しました。ベース教材：kofujimura/generic-webapi（MIT）。
