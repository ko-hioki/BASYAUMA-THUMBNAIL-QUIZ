# Claude Code 開発コンテキスト

このファイルは Claude Code がリポジトリで作業する際の前提情報。新しいセッションを始めるたびに最初に読まれる想定で書かれている。

## プロジェクト概要

バシャウマのYouTubeショートのサムネイルを見て料理の成功/失敗をBGM判定で当てるクイズアプリ。

## アーキテクチャ

**シングルファイル設計**: すべてが `index.html` 一個に収まっている。これは意図的で、ビルド不要・依存ゼロでブラウザで直接開ける状態を維持するため。

```
index.html
├── <script src="cdn.tailwindcss.com">      # Tailwind CDN
├── <script src="react@18 production">      # React + ReactDOM
├── <script src="@babel/standalone">        # JSX をブラウザで変換
└── <script type="text/babel">              # メインのアプリコード
    ├── const I = {...}                     # インラインSVGアイコン (lucide-style)
    ├── ヘルパー関数群
    │   ├── extractYouTubeId(input)         # URL→ID 抽出
    │   ├── fileToDataUrl(file, ...)        # アップロード画像を縮小+JPEG化
    │   └── safeGetSync/safeSetSync(key)    # localStorage ラッパー
    ├── const SEED_VIDEOS = [...]           # 初期データ20本 ← 編集対象
    ├── コンポーネント群
    │   ├── Thumbnail / CascadingImage      # サムネ多段フォールバック
    │   ├── Stamp                           # 成功/失敗の朱印演出
    │   ├── PaperBackground                 # 和紙風背景
    │   ├── QuizCard                        # メインのクイズUI
    │   ├── EmptyState                      # 動画ゼロ時の表示
    │   ├── AddVideoForm                    # 動画追加フォーム
    │   └── VideoList                       # 動画一覧/編集画面
    └── function App()                      # ルート、state管理
```

## 重要な設計判断とハマりどころ

### サムネ取得は画像URL方式

YouTube embed iframe (`<iframe src="youtube.com/embed/...">`) は **`file://` プロトコルで動かない** (エラー153)。サムネは必ず画像URLで取得する：

```
https://i.ytimg.com/vi/{ID}/hqdefault.jpg
https://img.youtube.com/vi/{ID}/hqdefault.jpg  (フォールバック)
https://i.ytimg.com/vi/{ID}/mqdefault.jpg      (低画質フォールバック)
```

`Thumbnail` コンポーネントの `useIframe` prop は false 固定で運用している。**iframe 方式に戻してはいけない**。

### CSP / 画像取得失敗の対策

claude.ai の artifact preview など、画像も iframe もブロックされる環境がある。この場合のフォールバックとして **ユーザーがローカル画像をアップロードして data URL として保存** する仕組みがある (`AddVideoForm` の `handleFileChange`)。最優先で `customThumb` が表示される。

### localStorage のキー命名

スキーマを変更したらキーをバンプする (`v1` → `v2` → `v3`)。データ構造を破壊的に変更すると古いユーザーで JSON.parse が失敗するため。現状：

- `basyauma_quiz_videos_v4` — 動画リスト
- `basyauma_quiz_stats_v1` — `{ correct, total }`

### SEED_VIDEOS マージロジック

App の初期ロード時 (`useEffect(() => {...}, [])`) で、保存済みデータと SEED_VIDEOS を ID で diff してマージする。ユーザーが動画を判定した結果は保たれたまま、新しいシードだけが追加される。SEED_VIDEOS にエントリを足すときはこの挙動を意識する。

### BGM判定の信頼性

現在の SEED_VIDEOS は `@basyauma/shorts` からランダム抽出した20本で、`result` はすべて仮で `"success"` を入れている。**未検証なので各動画のBGMを聴いて成功/失敗を判定する必要がある**。

ユーザーが判定の修正を依頼してきたら、`SEED_VIDEOS` の該当エントリの `result` を変更すればOK。**ただし既存ユーザーの localStorage を上書きするわけではない** ので、SEED の修正は新規ユーザーのデフォルトを変えるだけ。既存ユーザーは編集画面で個別に修正してもらう (もしくは破壊的にやり直したいときは `STORAGE_KEY` のバージョンを上げる)。

### Tailwind について

CDN版の Tailwind を使っているので、PurgeCSSなしで全クラスが使える反面、本番運用で重くなる。ただし1ページのみのアプリなので問題なし。`tailwind.config` でカスタムカラーを定義していないため、和風カラーは全部インラインスタイル (`style={{ color: "#c4302b" }}`) で書かれている。これは意図的で、CDN版だとカスタム設定が面倒なため。

## コード規約

- **コンポーネントは関数コンポーネント+Hooks**。クラスコンポーネントは使わない。
- **Tailwind優先、足りないところはインラインstyle**。CSSファイルは作らない。
- **絵文字は使わない** (バシャウマの世界観に合わない)。
- **和風配色**: 朱色 `#c4302b` (成功), 藍色 `#1f3a5f` (失敗), 和紙クリーム `#f5ecd7` / `#fdf7e8`, 墨 `#2a2118`, 金 `#c89b3f`。
- **フォント**: Shippori Mincho (見出し・スタンプ), Zen Kaku Gothic New (UI・本文)。
- **シャドウは`box-shadow: NpxNpx0 #2a2118`** の硬いオフセットスタイルで統一 (浮世絵的な硬さを出すため)。

## バシャウマについての豆知識

- 元お笑い芸人の料理系YouTuber、登録者45万人超。
- 突飛な実験的レシピを作り独自のワードセンスで感想を述べる「自炊日記」シリーズが看板。
- 「いなり」を別料理と組み合わせる「イナライズ」シリーズあり。
- 動画では成功時にケルト調のBGM「Harvest」(PeriTune)、失敗時に悲しいピアノ「遠い港の夜景」(甘茶の音楽工房) が流れる。視聴者は開いた瞬間に結果が分かる仕組み。
- 「成功」「失敗」の判定基準は判然としないことも多い (例: 普通にパニーニ作っても、ヘアジェルの手で食べたから失敗判定、など)。

## 動画追加のための情報源

- 公式チャンネル: https://www.youtube.com/@basyauma/shorts
- TikTok: https://www.tiktok.com/@basyauma.com
- ファンによるまとめ: https://note.com/ginji392/n/n4f84c5948650 (傑作8選)

## よくある依頼と対応方針

| 依頼 | 対応 |
|---|---|
| BGM判定を修正したい | `SEED_VIDEOS` の `result` を編集 |
| 動画を追加したい | `SEED_VIDEOS` に追記 (既存ユーザーには初期ロード時にマージされる) |
| サムネが出ない動画がある | URL多段フォールバックを追加するか、アップロード機能の存在を案内 |
| 機能追加 | App コンポーネントに state を追加し、QuizCard等に prop で渡す。シングルファイル維持 |
| ビルドツール導入したい | Hiokiさんに確認。シングルファイル維持の方針なので原則NG |

## 連絡

- リポジトリオーナー: Hioki (Kayac勤務)
- 開発履歴: claude.ai のチャットで設計を行い、HTMLファイルとして書き出した。Claude Code で継続開発する。
