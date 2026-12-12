# model-downloader-katte

> [!NOTE]
> このリポジトリは、tori29umai0123 さんの [ComfyUI-Model_Downloader](https://github.com/tori29umai0123/ComfyUI-Model_Downloader) を勝手にカスタマイズしたものです。
> 元の作者とは関係ありません。このリポジトリの不具合や要望は、元のリポジトリではなくこちらに送ってください。

HuggingFace と CivitAI から ComfyUI の `models` フォルダへモデルをダウンロードするカスタムノードです。

## 元のノードからの主な変更点

- **ノード名の変更**: 元のノードと同時にインストールできるよう、登録名と表示名に `katte` を付けています
- **ドメインの読み替え**: `config.ini` の設定で、アクセス先のドメインをミラーなどに置き換えられます
- **保存先のドロップダウン**: 保存先フォルダの先頭部分をドロップダウンで選び、テキスト欄の入力と結合できます
- **HuggingFace Directory Downloader の保存先チェック**: `..` や絶対パスで `models` の外に保存できないようにしています

| ノード（表示名） | 登録名 | 用途 |
|---|---|---|
| Model Downloader (HF/CivitAI) [katte] | `ModelDownloaderKatte` | URL を指定してファイル、または HuggingFace のフォルダをダウンロード |
| HuggingFace Directory Downloader [katte] | `HuggingFaceDirectoryDownloaderKatte` | モデルIDを指定して HuggingFace のリポジトリ全体をダウンロード |
| Model Downloader from INI [katte] | `ModelDownloaderFromINIKatte` | `models.ini` に書かれたモデルを一括ダウンロード |

どのノードも `Add Node` → `utils` にあります。

## インストール

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/yoyo-real/model-downloader-katte
```

ComfyUI を再起動すると使えるようになります。

## 設定（config.ini）

`config.ini.example` をコピーして `config.ini` を作り、必要な項目を書きます。`config.ini` は `.gitignore` に入っています。

```bash
cd ComfyUI/custom_nodes/model-downloader-katte
cp config.ini.example config.ini
```

```ini
[API_KEYS]
# CivitAI: 多くのモデルで必要 https://civitai.com/user/account
civitai_api_key = xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
# HuggingFace: プライベート/Gated モデルで必要 https://huggingface.co/settings/tokens
huggingface_token = hf_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

[DOMAIN_REWRITE]
# globパターン = 置換先。上から順に、最初にマッチしたものを使います
huggingface.co = hf-mirror.example.com
# 置換先に "://" を含めるとスキームも置き換えます
*.civitai.com = http://192.168.0.10:8080

[SUBDIRECTORIES]
# 保存先ドロップダウンの候補（カンマまたは改行区切り）
presets = checkpoints, loras, loras/SDXL, vae, controlnet/lineart
```

- **API_KEYS**: API キーはノードの画面からは入力できないので、ここに書きます
- **DOMAIN_REWRITE**
  - ファイル本体のダウンロードに加えて、HuggingFace のファイル一覧 API と CivitAI のファイル名取得 API にも適用されます
  - API キーやトークンも、読み替え先にそのまま送られます
  - 入力した URL が HuggingFace や CivitAI のものでなくても、読み替えた後の URL がそうであれば、対応する URL として扱います
  - `*.civitai.com` は `civitai.com` 自体にはマッチしません。両方を対象にする場合は2行に分けて書いてください
  - `models.ini` には読み替える前の URL が記録されます
- **SUBDIRECTORIES**
  - 書かない場合は、ComfyUI のモデルフォルダ（`checkpoints`、`loras`、`vae` など）が候補になります
  - 変更した後は、ブラウザを再読み込みすると反映されます

## Model Downloader (HF/CivitAI) [katte]

| 入力 | 説明 |
|---|---|
| `url` | ダウンロードする URL（下の表を参照） |
| `subdirectory_preset` | 保存先の先頭部分。`(none)` なら `subdirectory` だけを使います |
| `subdirectory` | 保存先（`models` 以下）。`subdirectory_preset` の後ろに結合します |
| `filename` | 保存するファイル名。空なら URL や CivitAI API から自動で決めます |
| `exclude_files` | フォルダの URL のときに除外するファイル名（カンマ区切り、完全一致） |
| `expected_hash` | SHA-256 ハッシュ。指定すると、ダウンロード後に照合します |
| `max_retries` | 失敗やハッシュ不一致のときの最大試行回数 |

保存先の例:

| `subdirectory_preset` | `subdirectory` | 保存先 |
|---|---|---|
| `loras` | `SDXL` | `models/loras/SDXL/` |
| `loras` | （空） | `models/loras/` |
| `(none)` | `checkpoints/anime` | `models/checkpoints/anime/` |
| `(none)` | （空） | `models/checkpoints/` |

対応する URL:

| 種類 | 例 |
|---|---|
| HuggingFace のファイル | `https://huggingface.co/{user}/{repo}/resolve/{revision}/{path}` |
| HuggingFace のフォルダ | `https://huggingface.co/{user}/{repo}/tree/{revision}/{path}` |
| CivitAI | `https://civitai.com/api/download/models/{versionId}?type=Model&format=SafeTensor` |

- 保存先に `..`、絶対パス、ドライブレターは使えません
- 同じ名前のファイルがすでにあれば、ダウンロードしません。ただし `expected_hash` が一致しない場合はダウンロードし直します
- フォルダの URL を指定すると、中のファイルをサブフォルダごと保存します。すでにあるファイルはスキップします
- ダウンロードしたファイルは `models.ini` に記録されます。フォルダの URL の場合は、ファイルごとに記録されます
- 出力: `status`（結果メッセージ）、`file_path`（保存したファイルのパス）

## HuggingFace Directory Downloader [katte]

| 入力 | 説明 |
|---|---|
| `model_id` | HuggingFace のモデルID（例: `Qwen/Qwen2-VL-7B-Instruct`） |
| `save_folder_preset` | 保存先の先頭部分。`(none)` なら `save_folder` だけを使います。候補は Model Downloader と同じです |
| `save_folder` | 保存先（`models` 以下）。`save_folder_preset` の後ろに結合します |
| `exclude_files` | 除外するファイル名（カンマ区切り、完全一致） |
| `revision` | ブランチ名またはタグ名（既定: `main`） |
| `max_retries` | ファイルごとの最大試行回数 |

- リポジトリ名のフォルダが作られ、その中にリポジトリと同じ構成で保存されます
  - 例: `save_folder` が `LLM`、`model_id` が `Qwen/Qwen2-VL-7B-Instruct` の場合は `models/LLM/Qwen2-VL-7B-Instruct/` に保存します
- すでにあるファイルはスキップします。ハッシュの照合はしません
- `models.ini` には、ファイルごとではなく、リポジトリ単位で1つ記録されます
- 出力: `status`（結果メッセージ）、`download_path`（保存先フォルダ）

## Model Downloader from INI [katte]

| 入力 | 説明 |
|---|---|
| `ini_file_path` | INI ファイルのパス。空ならこのフォルダの `models.ini` を使います。相対パスは、このフォルダを基準に解釈します |
| `max_retries` | 最大試行回数 |
| `skip_existing` | すでにあるファイルをスキップします |

- 出力: `status`（結果メッセージ）、`summary`（件数の集計）

### models.ini の書き方

ダウンロードすると、このフォルダの `models.ini` に自動で記録されます。このファイルを別の PC にコピーして一括ダウンロードすれば、同じモデル構成を再現できます。手で書くこともできます。

```ini
# ファイル（Model Downloader と同じ動き）
[sdxl_BWLine_safetensors]
url = https://huggingface.co/tori29umai/lineart/resolve/main/sdxl_BWLine.safetensors
subdirectory = loras/SDXL
filename = sdxl_BWLine.safetensors
hash = 07c59708361b3e2e4f0b0c0f232183f5f39c32c31b6b6981b4392ea30d49dd57

# リポジトリ全体（HuggingFace Directory Downloader と同じ動き）
[HF_DIR_Qwen2_VL_7B_Instruct]
type = huggingface_directory
model_id = Qwen/Qwen2-VL-7B-Instruct
save_folder = LLM
revision = main
exclude_files = README.md, .gitattributes
```

| キー | 必須 | 既定値 |
|---|---|---|
| `url` | ファイルの場合は必須 | |
| `subdirectory` | | `checkpoints` |
| `filename` | | 自動 |
| `hash` | | なし |
| `type` | リポジトリの場合は `huggingface_directory` | `file` |
| `model_id` | リポジトリの場合は必須 | |
| `save_folder` | | `LLM` |
| `revision` | | `main` |
| `exclude_files` | | `README.md, .gitattributes` |

`filepath`、`file_count`、`timestamp` は記録用の値で、ダウンロードには使いません。

## うまくいかないとき

- **401 Unauthorized（CivitAI）**: `config.ini` に `civitai_api_key` を書いてください
- **403 Forbidden（HuggingFace）**: モデルページで利用規約に同意し、`config.ini` に `huggingface_token` を書いてください
- **ハッシュが一致しない**: ハッシュの値を確認してください（大文字と小文字は区別しません）
- **ドロップダウンに候補が出ない、または古い**: `config.ini` を変えた後は、ブラウザを再読み込みしてください
- **古いワークフローで値がずれる**: 元のノードや以前のバージョンで保存したワークフローは、ノード名や入力欄の並びが違います。ノードを置き直してください

## ライセンス

Apache License 2.0（[LICENSE](LICENSE)）。元のリポジトリのライセンスを引き継いでいます。
