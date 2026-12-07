# 手動修正の記録

自分で書いたコードを、質問用のチャット（卒業研究コード質問）で直したときの記録である。
対象のコードは graduationResearch2 のものである（このリポジトリには、記録だけを置いている）。

## 記録のルール

- 修正は 2 種類に分けて、通し番号で管理する。
  - **G-xx（文法）**：Python の書き方の誤り。エラーの原因になったもの、版によって動かなくなるもの。
  - **A-xx（アルゴリズム）**：処理の考え方やデータ構造の誤り、設計の改善。
- 1 件ごとに、対象・修正前・修正後・理由・状態を書く。
- 状態は次の 3 つで示す。
  - **済**：直して動作を確かめた。
  - **未確認**：直し方は伝えたが、反映したかは確かめていない。
  - **未対応**：あとで直す。
- 記録は、ある程度たまったところでまとめて追記する。日付ごとに新しい節を作り、過去の節は書き換えない。状態が変わったときは、新しい節に書く。

---

## 2026-12-07 アノテーション JSON の読み込み（annotations.py の準備）

対象：アノテーション JSON（`pneumonia-challenge-annotations-adjudicated-kaggle_2018.json`）を読み込み、中身を表示する試作のプログラム。

### 修正前のコード

```python
import json
from pathlib import Path

jsonPath = "..\..\..\data\raw\pneumonia-challenge-annotations-adjudicated-kaggle_2018.json"

jsonData = json.loads(Path(jsonPath)).read_text(encoding = "utf-8")

print(f"labelGroups in json :{jsonData["labelGroups"]}")
print(f"annotations:{jsonData["annotations"]}")

labelGroups = jsonData["labelGroups"]
print(labelGroups)
```

エラー：`TypeError: the JSON object must be str, bytes or bytearray, not WindowsPath`

### 文法の修正

#### G-01 `json.loads` のかっこの位置【済】

- 修正前：`json.loads(Path(jsonPath)).read_text(encoding = "utf-8")`
- 修正後：`json.loads(Path(jsonPath).read_text(encoding="utf-8"))`
- 理由：
  - `json.loads(...)` の閉じかっこが早いため、ファイルの中身ではなく `Path`（ファイルの場所）が渡っていた。これが上のエラーの原因である。
  - `json.loads` と `json.load` は、受け取るものが違う。

  | 関数 | 受け取るもの |
  |---|---|
  | `json.loads(s)` | JSON の**文字列**（`s` は string の意味） |
  | `json.load(f)` | **開いたファイル** |

  - どちらも、ファイルの場所を直接は受け取らない。開いたファイルを渡す書き方は次のとおりである。

  ```python
  with open(path, encoding="utf-8") as f:
      a = json.load(f)
  ```

#### G-02 パスの文字列の `\` が特別な文字に化ける【済】

- 修正前：`"..\..\..\data\raw\pneumonia-..."`
- 修正後：`"../../../data/raw/pneumonia-..."`（`/` で書く）。先頭に `r` を付けて、`r"..\..\..\data\raw\..."` と書いてもよい。
- 理由：
  - 普通の文字列の中では、`\r` は「復帰（キャリッジリターン）」という特別な 1 文字になる。このため、`\raw` の部分が化けて、ファイルが見つからなくなる。
  - `\d`、`\p`、`\.` では、`SyntaxWarning` という警告が出る。
  - `/` で書けば、Windows でも Colab（Linux）でもそのまま動く。

#### G-03 f-string の中で外側と同じ `"` を使っている【未確認】

- 修正前：`f"labelGroups in json :{jsonData["labelGroups"]}"`
- 修正後：`f"labelGroups in json :{jsonData['labelGroups']}"`
- 理由：外側と内側で同じ引用符を使う書き方は、Python 3.12 以上でしか通らない。3.11 以下では `SyntaxError` になる。このリポジトリは Python 3.10 以上を前提にしているので、内側は `'` にしておく。

#### G-04 Windows では `encoding="utf-8"` を必ず付ける【済】

- 対象：`read_text()` や `open()` でテキストのファイルを読む箇所すべて。
- 理由：日本語の Windows では、文字コードを指定しないと cp932（Shift_JIS）で読もうとする。このため、ファイルによっては `UnicodeDecodeError` になる。Colab（Linux）では起きないので、気づきにくい。

### アルゴリズムの修正

#### A-01 `annotations` の場所（JSON の構造の理解）【済】

- 修正前：`jsonData["annotations"]`（`KeyError` になる）
- 修正後：`jsonData["datasets"][0]["annotations"]`
- 理由：JSON のいちばん上のキーは、`id`、`createdAt`、`updatedAt`、`name`、`description`、`isPrivate`、`labelGroups`、`datasets` である。`annotations` は `datasets` の中にある。`datasets` はリストだが要素は 1 個しかないので、`[0]` で取り出す。

  ```
  jsonData
  ├── "labelGroups"（リスト、7 個）   ← ラベルの ID と名前の対応
  └── "datasets"（リスト、1 個）
        └── [0]["annotations"]（リスト、83,809 件） ← 注釈の本体
  ```

#### A-02 大きなデータを全部 `print` しない【未確認】

- 修正前：`print(f"annotations:{jsonData["annotations"]}")`
- 修正後：

  ```python
  print(len(annotations))   # 83809
  print(annotations[0])     # 1 件だけ見る
  ```

- 理由：83,809 件を全部表示すると、画面が埋まって止まったように見える。中身を確かめるときは、件数と先頭の 1 件だけを表示する。

#### A-03 相対パスは「実行したフォルダ」が起点になる【未対応】

- 現状：`"../../../data/raw/..."` のような相対パスで、ファイルを指定している。
- 直す方針：`annotations.py` として仕上げるときに、次のようにする。
  - ファイルの場所は、関数の引数で受け取る。
  - 呼び出す側では、`paths.raw_dir()` から場所を作って渡す。

  ```python
  from gradresearch2 import paths
  json_path = paths.raw_dir() / "pneumonia-challenge-annotations-adjudicated-kaggle_2018.json"
  ```

- 理由：
  - 相対パスの起点は、プログラムのファイルの場所ではなく、実行したときのフォルダである。このため、別のフォルダから実行すると、ファイルが見つからなくなる。
  - `paths.raw_dir()` を使えば、Colab とローカル PC のどちらでも、実行するフォルダに関係なく動く。

### 修正後のコード（2026-12-07 時点）

```python
import json
from pathlib import Path

jsonPath = Path("../../../data/raw/pneumonia-challenge-annotations-adjudicated-kaggle_2018.json")

jsonData = json.loads(jsonPath.read_text(encoding="utf-8"))

labelGroups = jsonData["labelGroups"]
annotations = jsonData["datasets"][0]["annotations"]

print(f"labelGroups: {len(labelGroups)} 個")
for g in labelGroups:
    print(g["name"], [l["name"] for l in g["labels"]])

print(f"annotations: {len(annotations)} 件")
print(annotations[0])
```

結果：`jsonData` と、`labelGroups`・`annotations` を取り出すところまで動いた（ユーザーが確認）。

---

## 2026-12-07（2） ラベルの ID と名前の対応表（`labels` 辞書）の作成

対象：`labelGroups` から、ラベルの ID → （グループ名, ラベル名）の辞書を作る部分。

### 修正前のコード

```python
labels = {label["id"]:(labelGroups["name"],label["name"].strip()) for label in labelGroups["labels"]}
```

エラー：`TypeError: list indices must be integers or slices, not str`（エラーの全文は未確認。コードから判断した）

### 文法の修正

#### G-05 内包表記で `for` を 2 つ並べるときの順番【済】

- 修正後：

  ```python
  labels = {label["id"]: (group["name"], label["name"].strip())
            for group in labelGroups
            for label in group["labels"]}
  ```

- 理由：
  - 内包表記で `for` を 2 つ並べるときは、**外側のループを左（先）に**書く。
  - 上の 1 行は、次の for 文と同じ意味である。

    ```python
    labels = {}
    for group in labelGroups:            # 外側：グループを 1 つずつ
        for label in group["labels"]:    # 内側：そのグループのラベルを 1 つずつ
            labels[label["id"]] = (group["name"], label["name"].strip())
    ```

  - 順番を逆にすると、内側の `for` で `group` がまだ決まっていないので、`NameError` になる。

### アルゴリズムの修正

#### A-04 リストと、その中の辞書を区別する（`labelGroups` はリスト）【済】

- 修正前：`labelGroups["name"]`、`labelGroups["labels"]`
- 修正後：まず `for group in labelGroups` でグループ（辞書）を 1 つずつ取り出し、`group["name"]`、`group["labels"]` と書く。
- 理由：
  - `labelGroups` は、グループ 7 個の**リスト**である。`"name"` と `"labels"` を持つのは、リストの中の一つ一つのグループ（**辞書**）である。
  - リストの中身は `labelGroups[0]` のように番号で取り出す。文字列で `["labels"]` と指定すると、`TypeError` になる。

    ```
    labelGroups（リスト）
    ├── [0] {"name": "Default group", "labels": [...]}   ← 辞書
    ├── ...
    └── [6] {"name": "Adjudication",  "labels": [...]}
    ```

  - 確かめ方：`type(labelGroups)` が `list`、`type(labelGroups[0])` が `dict` になる。

- 確かめること：`len(labels)` は 46 になるはずである。グループごとのラベルの数は次のとおりである。
  - Default group：6
  - QA：7
  - Team 1：9
  - Team 2：8
  - Team 2a：8
  - Calculated：3
  - Adjudication：11

  46 より少なければ、グループの間で同じ ID が使われていて、あとのもので上書きされている。

結果：`labels` 辞書を作れた（ユーザーが確認）。

### これまでの項目の状態（2026-12-07 時点）

| 番号 | 内容 | 状態 |
|---|---|---|
| G-01 | `json.loads` のかっこの位置 | 済 |
| G-02 | パスの文字列の `\` が化ける | 済 |
| G-03 | f-string の中の `"` | 未確認 |
| G-04 | `encoding="utf-8"` を付ける | 済 |
| G-05 | 内包表記の `for` の順番 | 済 |
| A-01 | `annotations` の場所 | 済 |
| A-02 | 大きなデータを全部 `print` しない | 未確認 |
| A-03 | 相対パスをやめて `paths.raw_dir()` を使う | 未対応（annotations.py に仕上げるとき） |
| A-04 | リストと辞書の区別 | 済 |
