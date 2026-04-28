# バシャウマ 成功か失敗 当てクイズ

[バシャウマ](https://www.youtube.com/@basyauma)のショート動画のサムネイルを見て、料理が「成功」だったか「失敗」だったかを当てるクイズアプリ。判定はBGM（成功＝ケルト曲「Harvest」、失敗＝悲しいピアノ）で行われている。

## 起動方法

ローカルで開くだけ。ビルド不要。

```bash
# 一番シンプル：ブラウザで直接開く
open index.html

# もしくはローカルサーバー経由 (file:// 制限を回避したいとき)
python3 -m http.server 8000
# → http://localhost:8000/ にアクセス
```

GitHub Pages にもそのままデプロイ可能（Settings → Pages → Deploy from branch / `main` / `/(root)`）。

## 構成

```
.
├── index.html        # 全部入りの単一HTML (React + Tailwind + Babel CDN)
├── README.md         # このファイル
└── .claude/
    └── CONTEXT.md    # Claude Code 向けの開発コンテキスト
```

シングルファイル構成。React/Tailwind/Babelは CDN から読み込み、依存関係なし。データは `localStorage` に保存される。

## 使い方

1. 起動すると、登録済み20本のショート動画からランダムにサムネが出題される。
2. 「成功」「失敗」のどちらかをタップ。
3. 答え合わせ後、「動画を見る」でYouTubeを開いてBGMを確認、「次の問題」で次へ。
4. 右上の鉛筆アイコンから動画一覧画面に遷移。新規追加・判定の修正・削除ができる。
5. サムネが取れない場合、追加画面の「サムネ画像をアップロード」ボタンでローカル画像を当てられる（縮小+JPEG圧縮されてdata URLで保存）。

## データ構造

`localStorage` の `basyauma_quiz_videos_v4` に動画リストが保存される。

```ts
type Video = {
  id: string;            // YouTube video ID (11文字)
  result: "success" | "fail";
  title?: string;        // メモ
  customThumb?: string;  // data URL (アップロード画像があれば)
};
```

統計は `basyauma_quiz_stats_v1` に `{ correct, total }` で保存。

## 既知の課題 / TODO

- [ ] **BGM判定の検証**: SEED_VIDEOSは @basyauma/shorts からランダム抽出した20本で、`result` はすべて仮で `"success"`。各動画のBGMを聴いて成功/失敗を判定し、修正する必要あり。
- [ ] **動画の追加**: バシャウマチャンネルから20本以上の追加。
- [ ] **連続正解コンボ機能**: 連続正解時の演出。
- [ ] **チャレンジモード**: 10問1セットでタイムアタック。
- [ ] **共有機能**: 動画リストをURL化して友人に共有。

## Claude Code への開発依頼

このリポジトリで Claude Code を起動すれば、`.claude/CONTEXT.md` を自動で読んでコードベースを理解する。よくある依頼例：

- 「BGM判定を一括で見直したい。各動画の判定を一覧で表示して」
- 「SEED_VIDEOSに新しい動画を5本追加して」
- 「連続正解コンボの演出を追加して」
- 「チャレンジモード(10問1セット)を実装して」

## ライセンス / クレジット

- 動画コンテンツの権利は [バシャウマ](https://www.youtube.com/@basyauma) 氏に帰属。
- 本アプリはファンメイドの非公式ツール。
