# Shiki Soku Ze Ku (色即是空)

[English](README.md) | 日本語

ComfyUIを簡単に扱うための統合UIです。

### ダウンロード(zip) → https://github.com/livryl/ShikiSokuZeKu/releases/tag/v1.0.8B

リリースページ下部の **Assets** にある zip をダウンロードしてください(「Source code」ではありません)。

※ 英語版・フランス語版のローカライズ([LOCALISATION_EN.md](LOCALISATION_EN.md) / [LOCALISATION_FR.md](LOCALISATION_FR.md))は、ファンの方が提供してくださったコミュニティ版です。旧バージョンをもとにしていて、その後のアップデートには対応していません。

## 主な機能

- **画像**: 画像生成(T2I)/ 画像から画像(I2I)/ PNG Info 読込
  - 対応タイプ: Anima / SDXL / Krea2 / Flux2 Klein / Z-Image
- **動画**: MiniMax H3(参照画像・音声 / シーン分割で長尺 / シード探し / 高速化 / GGUF対応)
- **音楽**: Stable Audio 3 / ACE-Step 1.5 / ACE Music Flash
- **音声**: Irodori-TTS v5(リファレンス音声 / スタイル指定 / 絵文字・タグパレット)
- **便利機能**: サムネ付きモデル一覧 / LoRA管理 / プロンプト拡張(日本語→英語にも使えます)/ タグ予測変換

## 必要なもの

1. Windows
2. ComfyUI(先に起動しておく)
   - 標準のURL: http://127.0.0.1:8188
   - StabilityMatrix 版でも、通常の ComfyUI でも使えます
3. Python 3.10 以上
   - start.bat が自動で探します。無い場合は python.org から入れてください
   - インストーラーで「Add python.exe to PATH」にチェックを入れてください
4. 使いたい機能のモデル・ノード(下の「機能ごとに必要なもの」を参照)

※ 生成の重さはモデルによって変わります。作者の環境は RTX 3060 12GB です。

## 初回セットアップ

1. ComfyUI を起動する
2. start.bat をダブルクリック
   - 初回だけ、専用の環境(Data\venv)を作って必要なものを入れます(インターネット接続が必要・数分かかります)
   - 終わるとブラウザが自動で開きます
3. 必要なら、画面右上の ⚙ で次を設定して「保存して閉じる」
   - 一般 > ComfyUIのURL(標準のままなら変更不要)
   - フォルダ > モデル / LoRA のフォルダ(任意)
     - 空欄でも動きます(ComfyUI が見えているモデル一覧を使います)
     - 指定するとサムネイルが表示されます
     - ※ ComfyUI 側でも同じフォルダを読む設定にしてください
4. T2I タブでモデルを選んで「生成する」

2回目以降は、start.bat か、自動で作られる「Shiki Soku Ze Ku.lnk」で起動します。
起動中にもう一度起動すると、いまのUIを開き直します。
終了は画面右上の「⏻ 終了」です(ブラウザのタブを閉じても、数秒後に自動で止まります)。

各機能の使い方は、画面右上の「📘」から読めます。

## セットアップタブ(モデル・ノードの導入補助)

ComfyUI を起動した状態でセットアップタブを開くと、機能ごとに必要なモデルやカスタムノードの不足を確認し、対応しているものは画面から導入できます。モデルやノードを自分で探して、フォルダへ置く手間を減らすための機能です。

- **モデル**: 足りないファイルを判定し、配布元から直接ダウンロードして ComfyUI の正しいフォルダへ置きます。途中再開・中断・空き容量チェックに対応し、既にあるファイルは上書きしません
  - 対応例: Qwen3.5 2B / Anima の VAE・テキストエンコーダ / MiniMax H3 / Stable Audio 3 / ACE-Step 1.5 通常版 / ACE Music Flash
  - 手動で用意するもの: Anima 本体 / MiniMax H3 の Turbo LoRA / Irodori-TTS v5 のモデル
- **カスタムノード**: `comfy_IrodoriTTS_v5` / `comfy_ShikiSoku_H3Cache` / ComfyUI-KJNodes / ComfyUI-GGUF / ComfyUI-MiniMaxH3-Accelerator の導入を補助します
  - 読み込み済み・導入済みだが未読込・未導入・手動、の状態を表示します
  - 既にあるフォルダは上書きしません。導入後は ComfyUI の再起動が必要です
  - `requirements.txt` がある場合は pip コマンドを案内するだけで、自動では実行しません
- ComfyUI の場所は自動検出します。合わない場合は設定欄で上書きできます

ダウンロードするモデルやノードは大きいものもあります。空き容量と、各配布元のライセンス・利用条件を確認してください。

## 機能ごとに必要なもの

使わない機能のものは不要です。モデル名は標準値で、設定で変更できます。

### 画像(T2I / I2I)

- **Anima**(基本の対応タイプ): Anima のモデル(diffusion_models)、必要なら Turbo LoRA
- **SDXL**: チェックポイント(checkpoints)
- **Krea2 / Flux2 Klein / Z-Image**: モデル本体のほかに CLIP と VAE が必要です
  - 初回起動時に `Data\workflow_krea2.json` などが自動で作られます。中の CLIP と VAE のファイル名を、自分の環境に合わせて書き換えてください
- Anima 以外は、作者の環境では未検証の部分があります

### 動画(MiniMax H3 の参照動画生成)

- MiniMax H3 に対応した版の ComfyUI
- モデル4つ
  - diffusion_models: `minimax_h3_ref2va_pruned_int8_convrot.safetensors`
  - text_encoders: `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`
  - vae: `minimax_h3_video_vae_int8_convrot.safetensors`(高速デコード版・標準。fp16版も使えます)
  - vae: `minimax_h3_audio_vae_fp32.safetensors`

以下は任意です。

- **Turbo**: Turbo LoRA(`minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors`)
- **高速化**: SageAttention は KJNodes が必要。Block Sparse Attention は ComfyUI 本体の機能です
- **残差キャッシュ(実験的)**: 別配布の `comfy_ShikiSoku_H3Cache` を custom_nodes に入れる
- **GGUF版**
  - ComfyUI-GGUF と、Ref2VA の GGUFモデル(Q3以上がおすすめ)
  - ComfyUI の起動オプションに `--bf16-unet` が必要
  - テキストエンコーダは、設定で「GGUFにしない」を選ぶのがおすすめ
  - 作者の環境では通常版の約2倍の時間がかかりました。ふだんは通常版がおすすめです

### 音楽

**Stable Audio 3 Medium**
- checkpoints: `stable_audio_3_medium.safetensors`
- text_encoders: `t5gemma_b_b_ul2.safetensors`
- 入手先: HuggingFace の Comfy-Org/stable-audio-3

**ACE-Step 1.5**(任意)
- diffusion_models: `acestep_v1.5_turbo.safetensors`
- text_encoders: `qwen_0.6b_ace15.safetensors` と `qwen_1.7b_ace15.safetensors`(または `qwen_4b_ace15.safetensors`)
- vae: `ace_1.5_vae.safetensors`
- ※ 設定の初期値は XL版の名前です。⚙設定 > 音楽 で、入れたモデルを選び直してください

**ACE Music Flash**(任意)
- ComfyUI 本体を 2026/12/11 以降の版に更新
- checkpoints: `ace_music_v1_flash_int8_convrot.safetensors`(約6.9GB)

### 音声(Irodori-TTS)

v1.0.8 から Irodori-TTS は **v5 のみ**対応です(v4対応は終了しました)。

- カスタムノード `comfy_IrodoriTTS_v5`(別配布)を入れ、ComfyUI を再起動してください
- checkpoints: Irodori-TTS v5 のモデル

### プロンプト拡張(任意・T2I / I2I / 動画 / 音楽)

- text_encoders: `qwen3.5_2b_bf16.safetensors`(入手先: HuggingFace の Comfy-Org/Qwen3.5)
- `Data\workflow_audio.json`(拡張の部品として使います)
- ⚙設定 > 一般の「プロンプト拡張機能を使う」で ON / OFF できます(初期は OFF)。モデルか `workflow_audio.json` が無い間は、ON でも拡張の欄は表示されません

## タグ予測変換のデータ(任意・同梱していません)

プロンプト入力中のタグ予測変換(danbooruタグ+日本語訳)には、外部で配布されているCSVを使います。

入手先: https://civitai.com/models/2018479/danbooru-tag-complete-csv-tagcompleteand

1. 上のページから zip をダウンロードして解凍する
2. 中の2つのファイルを `Data\` の直下に置き、名前を変更する
   - `danbooru_日付.csv` → `danbooru.csv`(必須)
   - `danbooru_translations_jp.csv` → `danbooru-jp.csv`(日本語訳。無いと日本語で検索できません)
3. UI を起動する(起動中なら「保存して再起動」)
   - 初回だけ `tags.json` を自動で作るため、少し時間がかかります

使わない時は、⚙設定 > 一般 > 「タグ予測変換を使う」を OFF にできます。
CSVの利用条件は、配布ページで確認してください。

## ファイルの自動整理(任意・初期はOFF)

⚙設定 > フォルダ の「ComfyUI側のファイル整理」を ON にすると、次のファイルを自動で削除します。

- コピー後に ComfyUI の output に残ったファイル
- このUIが ComfyUI の input に置いた画像・音声

ON にする時は、ComfyUI の output / input フォルダを指定してください。
削除するのは、指定フォルダの中の「このUIが作ったファイル」だけです。

## 過去バージョンからの更新方法

1. UIを「⏻ 終了」で止める
2. 念のため、今の `Data` フォルダをコピーしてバックアップする
3. 新しいファイルを、今のフォルダに**上書きコピー**する(フォルダごと削除して入れ直さない)
4. UIを起動して、右上が `v1.0.8` になっていれば完了

**`Data` の中で残すもの**
- `outputs\`(生成物)/ `venv\` / `thumbs\`
- `settings.json` / `config.json`(設定)
- タグ予測変換のCSVと `tags.json`
- 自動で作られた `workflow_sdxl.json` など

`workflow_api.json` / `workflow_audio.json` / `manual\` を自分で編集している場合は、上書き前に控えてください。
以前の `models.json` / `nodes.json` には、v4.1 のモデルや v4 ノードの項目が残る場合があります。不要であれば削除してください。次回、標準の内容で作り直されます。
新しい機能を使う場合は、「機能ごとに必要なもの」のモデル・ノードを追加してください。

## 困った時

- **「ComfyUIに接続できません」と出る**
  - ComfyUI が起動しているか、⚙設定のURLが合っているか確認してください
- **画面が開かない / すぐ終わる**
  - `Data\anima_ui.log` を確認してください。更新後の場合は、バックアップに戻すこともできます
- **更新したのに画面が古い**
  - 起動中のUIを終了してから、起動し直してください
- **動画・音楽・音声のタブが出ない**
  - 対応する `*_core.py` が `Data` にあるか確認してください。ある場合は `anima_ui.log` に理由が出ます
- **ACE Music Flash がほぼ無音・ノイズになる**
  - ComfyUI を `--use-sage-attention` で起動していると起きる場合があります。`--use-pytorch-cross-attention` で起動し直してください
- **SageAttention で `HostBuffer.read_file_slice failed` が出る**
  - ComfyUI の起動オプションに `--disable-pinned-memory` を付けると解消する場合があります
- **モデルが一覧に出ない**
  - ComfyUI 側で見えているか確認して、モデル横の 🔄 で再読込してください
- **「ComfyUIから見えないモデル」と警告が出る**
  - ⚙で指定したフォルダを、ComfyUI 側でも読むようにしてください(`extra_model_paths.yaml` など)

## ライセンス・注意

このソフトは無償配布です。

ComfyUI および各種モデル・カスタムノードを利用して動作します。
各モデル・カスタムノードのライセンスは、それぞれの配布元の規約に従ってください。

作者の個人利用環境で動作確認していますが、すべての環境での動作は保証しません。

UIの画面は、このPC内(127.0.0.1)だけで開きます。

## 制作

2026 ATF(えーてぃーえふ) Livryl https://x.com/ATFdrei

🌐 オフィシャルウェブサイト https://sites.google.com/view/ashentownfusion
(キャラクター図鑑・自作ゲーム・他のツールの紹介はこちら)
