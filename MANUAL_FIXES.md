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

---

## 2026-12-07（3） 前の節の訂正と状態の更新

### 訂正

- **A-04 の「`len(labels)` は 46 になるはず」は誤りである。正しくは 52 である。**
  - 各グループのラベルの数（6 + 7 + 9 + 8 + 8 + 3 + 11）の足し算を誤っていた。
  - ユーザーの結果（52）が正しい。ID の重複や上書きは起きていない。
- 最初の説明で、`labels` の例として `"L_1el": ("Calculated", "Lung Opacity")` と書いた（「仮」と添えていた）。実際の `L_1el` は、Team 1 の No Lung Opacity / Not Normal である。最終ラベルの ID は、`L_o8w`（Normal）、`L_yd0`（No Lung Opacity / Not Normal）、`L_v8n`（Lung Opacity）である。

### 状態の更新

- G-03（f-string の中の `"`）：未確認 → **済**（ユーザーが修正）

---

## 2026-12-07（4） `load_project` と `label_names` を関数にまとめる

### 修正前のコード

```python
import json
from pathlib import Path

#jsonPath = Path("../../../data/raw/pneumonia-challenge-annotations-adjudicated-kaggle_2018.json")


def load_project(path)->dict:
    """
    1.jsonファイルの読み込みと辞書への格納
    """
    jsonData = json.loads(Path(jsonPath).read_text(encoding="utf-8"))
    labelGroups = jsonData["labelGroups"]
    annotations = jsonData["datasets"][0]["annotations"]
    """
    2.対応表の作成
    """
    labels = labelnames(labelGroups)
    return labels

def labelnames(labelGroups:dict):
    labels = {label["id"]:(group["name"],label["name"].strip()) for group in labelGroups for label in group["labels"]}
    return labels
```

### 文法の修正

#### G-06 引数の `path` を使わず、コメントにした `jsonPath` を使っている【済】

- 修正前：`json.loads(Path(jsonPath).read_text(encoding="utf-8"))`
- 修正後：`json.loads(Path(path).read_text(encoding="utf-8"))`
- 理由：`jsonPath` の行をコメントにしたので、関数の中では `jsonPath` が定義されていない。このため、`NameError` になる。関数の中では、受け取った引数（`path`）を使う。

#### G-07 型ヒントが中身と合っていない【未確認】

- 修正前：`def labelnames(labelGroups:dict):`
- 修正後：`def label_names(project: dict) -> dict:`（JSON 全体を受け取る形。A-05）
- 理由：
  - `labelGroups` はリストである（A-04）。
  - 型ヒントは実行時には確かめられないのでエラーにはならないが、読む人を誤解させる。

#### G-08 関数の途中の `"""…"""` はコメントにならない【未確認】

- 修正前：関数の途中に `"""2.対応表の作成"""` と書いている。
- 修正後：`# 2. 対応表の作成` のように `#` で書く。
- 理由：
  - `"""` の文字列は、**関数の先頭に置いたときだけ** docstring（関数の説明）として扱われる。
  - 途中に置くと、何もしない文字列があるだけになる。

#### G-09 名前の付け方（任意）【未確認】

- 修正前：`jsonData`、`labelnames`
- 修正後：`json_data`、`label_names`
- 理由：
  - Python の慣習（PEP 8）では、変数名と関数名は小文字と `_` でつなぐ。
  - 関数名は、向こうのチャットの設計（`load_project`、`label_names`、`final_labels`、`reader_counts`）にそろえると、手直しのときに照らし合わせやすい。

### アルゴリズムの修正

#### A-05 `load_project` が `labels` だけを返している（関数の役割の分け方）【済】

- 修正前：`load_project` が次の 3 つをすべて行い、最後に `labels` だけを返す。
  1. JSON を読む
  2. `annotations` を取り出す
  3. 対応表を作る
- 修正後：関数ごとに役割を 1 つにする。

  | 関数 | 受け取るもの | 返すもの |
  |---|---|---|
  | `load_project(path)` | ファイルの場所 | JSON 全体 |
  | `label_names(project)` | JSON 全体 | `labels` 辞書 |
  | `final_labels(project, labels)` | JSON 全体と `labels` | ラベルの表と BBox の表 |

- 理由：
  - 関数の外に `labels` しか出てこないので、`annotations` が使えず、`final_labels` が作れない。
  - 関数の役割を 1 つにすると、関数ごとにテストを書ける。

#### A-06 確かめるための `print` は `if __name__ == "__main__":` にまとめる【未確認】

- 修正前：コメントにした `print` が、関数の中に散らばっている。
- 修正後：ファイルの最後にまとめる。

  ```python
  if __name__ == "__main__":
      from gradresearch2 import paths
      from gradresearch2.data.sources import SOURCES

      project = load_project(paths.raw_dir() / SOURCES["annotations"].filename)
      labels = label_names(project)
      print(len(labels))                                   # 52
      print(len(project["datasets"][0]["annotations"]))    # 83809
  ```

- 理由：
  - このブロックは、ファイルを直接実行したとき（`python annotations.py`）だけ動く。
  - ほかのファイルから `import` したときには動かない。
  - A-03 の `paths.raw_dir()` も、ここで使う。`from gradresearch2 import ...` を使うには、リポジトリのいちばん上で `pip install -e ".[dev]"` を 1 回実行しておく。

### A-03 の補足（状態は未対応のまま）

- 相対パスの起点は、**プログラムのファイルの場所ではなく、`python` を実行したときにターミナルが開いているフォルダ**である。
  - `src/gradresearch2/data/` から実行すれば、`../../../data/raw/…` はリポジトリの `data/raw/…` を指す。
  - リポジトリのいちばん上や Colab から実行すると、見つからない。
- `paths.py` は、自分のファイルの場所からリポジトリの場所を計算している（`Path(__file__).resolve().parents[2]`）。データのフォルダは、次の順で決まる。
  1. 環境変数 `GR2_DATA_DIR`
  2. Colab なら Drive の `MyDrive/graduationResearch2/data`
  3. ローカル PC なら `<リポジトリ>/data`
- ファイル名は、`SOURCES["annotations"].filename`（`sources.py`）にある。

---

## 2026-12-07（5） `final_labels` の作成

### 修正前のコード

```python
def final_labels(project:dict,labels:dict):
    """
    args
    project(dict):jsonファイルの中身(load_projectの戻り値)
    labels(dict):label(dict):ラベルid、グループ名、ラベル名
    return
    """
    info_image = project["datasets"][0]["annotations"]
    rows = []
    for info_list,labels_list in zip(info_image,labels):
        if labels_list["id"] != info_list["labelId"]:
            continue

        final_class = labels_list["id"][1]
        x = pd.notna if info_list["data"] == None else info_list["data"]["x"]
        y = pd.notna if info_list["data"] == None else info_list["data"]["y"]
        width = pd.notna if info_list["data"] == None else info_list["data"]["width"]
        hight = pd.notna if info_list["data"] == None else info_list["data"]["height"]

        info_dict_needed = {
            "study_uid":info_list["StudyInstanceUID"],
            "sinal_class":final_class,
            "x":x,
            "y":y,
            "w":width,
            "h":hight
        }
        rows.append(info_dict_needed)
    calc = pd.DataFrame(rows)

    images = (calc.groupby("study_uid").agg(final_class = ("final_class","first"),n_boxes = ("x","count")).reset_index())

    images["target"] = (images["final_class"] == "Lung Opacity").astype(int)
    boxes = calc.dropna(subset = ["x"])[["study_uid","x","y","w","h"]].reset_index(drop=True)

    return images,boxes
```

後半の pandas の部分（`pd.DataFrame` → `groupby` → `target` → `dropna`）は、方針どおりで正しかった。誤りはループの部分にあった。

### 文法の修正

#### G-10 値がないときに `pd.notna` を入れている【済】

- 修正前：`x = pd.notna if info_list["data"] == None else ...`
- 修正後：`"x": None if d is None else d["x"]`
- 理由：
  - `pd.notna` は「値があるかを調べる**関数**」で、「値がない」という印ではない。表の中に、関数そのものが入ってしまう。
  - 試すと、`count` が関数を 1 件と数え、`dropna` でも消えなかった。このため、BBox のない画像の `n_boxes` が 1 以上になり、BBox の表に BBox のない行が混ざる。
  - 値がないときは `None` を入れる。`pd.DataFrame` にしたとき、自動で `NaN` になる。

#### G-11 列名のつづり `"sinal_class"`【済】

- 修正前：`"sinal_class": final_class`
- 修正後：`"final_class": name`
- 理由：`rows` に入れる列名と、`groupby` で取り出す列名（`"final_class"`）が違うため、`KeyError` になる。

#### G-12 `== None` → `is None`【未確認】

- 理由：
  - `None` と比べるときは `is None` と書くのが、Python の決まりである（PEP 8）。
  - pandas や numpy の値を `==` で比べると、思わぬ結果になることがある。

#### G-13 同じ式を繰り返さない・つづり・docstring・import【未確認】

- `info_list["data"]` を 4 回書いている。`d = ann["data"]` と 1 回だけ変数に入れる。
- `hight` は `height` のつづり違い（同じ名前で使っているので動くが、直す）。
- docstring の `return` の説明が空。何を返すか（下の「レビューで示した例」）を書く。
- ファイルの先頭に `import pandas as pd` が必要である。pandas は `pyproject.toml` にまだ入っていない（`pip install pandas`）。

#### G-14 変数名が中身と合っていない【未確認】

| 修正前 | 中身 | 修正後 |
|---|---|---|
| `info_image` | 注釈 83,809 件の**リスト** | `annotations` |
| `info_list` | 注釈 **1 件の辞書**（リストではない） | `ann` |
| `labels_list` | `labels` のキー 1 つ（文字列） | 不要（A-07） |

- 理由：`info_list` という「リスト」の名前のせいで、2 つのリストを組にする `zip` を使う流れ（A-07）になったと考えられる。名前を中身に合わせると、取り違えを防げる。

### アルゴリズムの修正

#### A-07 `zip` で注釈と辞書を組にしている → 辞書は ID で引く【済】

- 修正前：`for info_list, labels_list in zip(info_image, labels):`
- 修正後：

  ```python
  for ann in annotations:
      group, name = labels[ann["labelId"]]   # 'L_v8n' → ('Calculated', 'Lung Opacity')
  ```

- 理由：
  - `zip` は、2 つのものを**先頭から順番に 1 つずつ組にする**。注釈 1 件のラベルが、たまたま同じ順番の位置にあるわけではない。
  - 短いほう（`labels` の 52 件）で止まるので、83,809 件のうち最初の 52 件しか見ない（実データで確かめた）。
  - 辞書を `for` で回すと、出てくるのは**キー（`'L_3gg'` などの文字列）だけ**である。このため、`labels_list["id"]` で `TypeError: string indices must be integers` になる。
  - 使い分けは次のとおりである。
    - `zip`：「同じ順番に並んだもの同士」を組にするとき
    - 辞書：「キーで直接引く」とき

#### A-08 `Calculated`（最終ラベル）だけを残す条件がない【済】

- 修正後：

  ```python
  if group != "Calculated":
      continue
  ```

- 理由：
  - 条件がないと、Team 1・Team 2・Team 2a・Adjudication などの読影者の注釈も、全部入ってしまう。
  - ID（`L_o8w` など）を直接書かず、グループ名で選ぶ。ID はデータの書き出しのたびに変わりうる記号で、テスト用の作り物の JSON では別の ID を使うためである。

#### A-09 `final_class` に ID の 2 文字目が入っている【済】

- 修正前：`final_class = labels_list["id"][1]`（`'L_v8n'` なら `'_'`）
- 修正後：A-07 で受け取った `name`（タプルの 2 番目）を使う。

### データ構造のメモ（修正ではないが、間違えやすい点）

- **`"Calculated"` は、注釈の中にはない。** `labelGroups` の中にある、グループの名前である。注釈が持っているのは `labelId`（`'L_v8n'` など）だけなので、`labels` 辞書で引いて初めてグループ名がわかる。
- **`data` の値は 2 通りある。**

  | `data` の値 | 件数 | どの注釈か |
  |---|---|---|
  | `None` | 51,785 件 | BBox を描かないラベル（Normal、Not Normal など） |
  | 辞書 | 32,024 件 | Lung Opacity。キーは `x`、`y`、`width`、`height` の 4 つ |

  - 注釈のリストの先頭 5 件は、すべて `None` である。BBox の入った最初の注釈は `annotations[5]` である。
  - 同じラベルなのに、BBox を持つ注釈と持たない注釈が混ざっている例はない。
- **`width`・`height` は 2 か所にある。**

  | 書き方 | 意味 |
  |---|---|
  | `ann["width"]`、`ann["height"]` | **画像**の大きさ（1024。BBox のない注釈では `None`） |
  | `ann["data"]["width"]`、`ann["data"]["height"]` | **BBox** の幅と高さ ← 使うのはこちら |

  `ann["width"]` と書くと、エラーにはならず、すべての BBox の幅が 1024 になる。

### レビューで示した例（実データで、期待される数と一致することを確かめた）

```python
def final_labels(project: dict, labels: dict):
    """最終ラベル（Calculated）から、画像ごとの表と BBox の表を作る。

    Args:
        project: JSON 全体（load_project の戻り値）
        labels: ラベル ID → (グループ名, ラベル名) の辞書（label_names の戻り値）

    Returns:
        images: 1 行 1 画像。study_uid, final_class, n_boxes, target
        boxes:  1 行 1 BBox。study_uid, x, y, w, h（1024px 基準）
    """
    annotations = project["datasets"][0]["annotations"]
    rows = []
    for ann in annotations:
        group, name = labels[ann["labelId"]]
        if group != "Calculated":
            continue
        d = ann["data"]
        rows.append({
            "study_uid": ann["StudyInstanceUID"],
            "final_class": name,
            "x": None if d is None else d["x"],
            "y": None if d is None else d["y"],
            "w": None if d is None else d["width"],
            "h": None if d is None else d["height"],
        })
    calc = pd.DataFrame(rows)

    images = (calc.groupby("study_uid")
                  .agg(final_class=("final_class", "first"),
                       n_boxes=("x", "count"))
                  .reset_index())
    images["target"] = (images["final_class"] == "Lung Opacity").astype(int)
    boxes = calc.dropna(subset=["x"])[["study_uid", "x", "y", "w", "h"]].reset_index(drop=True)

    return images, boxes
```

| 確かめる値 | 期待される数 |
|---|---|
| `len(rows)` | 33,968 |
| `len(images)` | 29,684 |
| `final_class` の内訳 | Lung Opacity 7,106、No Lung Opacity / Not Normal 12,788、Normal 9,790 |
| `images["target"].sum()` | 7,106 |
| `len(boxes)` と `images["n_boxes"].sum()` | どちらも 11,390 |

結果：ユーザーの `final_labels` が動いた（ユーザーが確認）。

### これまでの項目の状態（2026-12-07 時点）

「済」は、ユーザーが動いたと確認したことから、動くために必要だった修正を「済」としたもの。書き方の修正は、反映を確かめていないものを「未確認」としている。

| 番号 | 内容 | 状態 |
|---|---|---|
| G-01 | `json.loads` のかっこの位置 | 済 |
| G-02 | パスの文字列の `\` が化ける | 済 |
| G-03 | f-string の中の `"` | 済 |
| G-04 | `encoding="utf-8"` を付ける | 済 |
| G-05 | 内包表記の `for` の順番 | 済 |
| G-06 | 引数の `path` を使う | 済 |
| G-07 | 型ヒントを中身に合わせる | 未確認 |
| G-08 | 関数の途中のメモは `#` で書く | 未確認 |
| G-09 | 名前の付け方（PEP 8） | 未確認 |
| G-10 | 値がないときは `None` | 済 |
| G-11 | 列名のつづり `final_class` | 済 |
| G-12 | `is None` で比べる | 未確認 |
| G-13 | 同じ式を繰り返さない・つづり・docstring・import | 未確認 |
| G-14 | 変数名を中身に合わせる | 未確認 |
| A-01 | `annotations` の場所 | 済 |
| A-02 | 大きなデータを全部 `print` しない | 未確認 |
| A-03 | 相対パスをやめて `paths.raw_dir()` を使う | 未対応 |
| A-04 | リストと辞書の区別 | 済 |
| A-05 | 関数の役割を 1 つにする | 済 |
| A-06 | 確かめる `print` は `if __name__ == "__main__":` に | 未確認 |
| A-07 | 辞書は `zip` でなく ID で引く | 済 |
| A-08 | `Calculated` だけを残す | 済 |
| A-09 | `final_class` にラベル名を入れる | 済 |

---

## 2026-12-08 annotations.py の完成版と、「卒業研究コード修正」での手直し

完成版の annotations.py は、ユーザーが「卒業研究コード修正」のチャットに添付した。そのチャットで手直しし、graduationResearch2（ブランチ `claude/great-babbage-7k1yb4`）にプッシュした。

- 手直しの前の版：コミット `4260903`
- 手直しのあとの版：コミット `20b6d51`

手直しの番号は、graduationResearch2 の修正レポートの番号（R-37〜R-41）である。この節では、それを G・A に分けて記録する。

このチャットでも、手直しのあとの版を確かめた。テストは 30 件すべて通り、実データの件数も一致した。

| 確かめた値 | 結果 |
|---|---|
| 最終ラベルのある画像 | 29,684 |
| 最終ラベルの内訳 | Lung Opacity 7,106、No Lung Opacity / Not Normal 12,788、Normal 9,790 |
| BBox | 11,390 |
| 1 枚あたりの BBox の数 | 0 個：22,578、1 個：3,030、2 個：3,892、3 個：160、4 個：24 |
| 読影者の人数 | 1 人：24,401、2 人：667、3 人：4,602、4 人：14 |

### 前の節の項目の状態（完成版で確かめた）

| 番号 | 内容 | 状態 |
|---|---|---|
| G-07 | 型ヒントを中身に合わせる | 未対応のまま残っていた → G-15 として手直し |
| G-08 | 関数の途中のメモは `#` で書く | 済 |
| G-09 | 名前の付け方（PEP 8） | 一部（`jsonData` が残っていた。手直しで削除） |
| G-12 | `is None` で比べる | 済 |
| G-13 | 同じ式を繰り返さない・つづり・docstring・import | 一部（`final_labels` の docstring の return が空 → G-15 で手直し） |
| G-14 | 変数名を中身に合わせる | 一部（`ann`、`annotations` に直した。使わない `info_image` が残っていた → G-16） |
| A-02 | 大きなデータを全部 `print` しない | 済 |
| A-03 | 相対パスをやめて `paths.raw_dir()` を使う | 済（`if __name__ == "__main__":` の中で使っている） |
| A-06 | 確かめる `print` は `if __name__ == "__main__":` に | 済 |

### 文法の修正

#### G-15 型ヒントが実際の戻り値と合っていない（R-38）【向こうのチャットで手直し】

- 修正前：
  - `def load_project(path)->tuple[dict,dict]:`（実際は辞書を 1 つ返す）
  - `def final_labels(project:dict,labels:dict)->dict:`（実際は表を 2 つ返す）
- 修正後：
  - `def load_project(path: str | Path) -> dict:`
  - `def final_labels(project: dict, labels: dict[str, tuple[str, str]]) -> tuple[pd.DataFrame, pd.DataFrame]:`
- 理由：
  - 型ヒントは、関数が**受け取るもの**（`->` の前）と**返すもの**（`->` の後）を書く。
  - 値を 2 つ返す（`return images, boxes`）ときは、タプルとして返るので `tuple[A, B]` と書く。
  - `dict[str, tuple[str, str]]` は、「キーが文字列、値が（文字列, 文字列）のタプル」の辞書という意味である。
  - docstring の return にも、列名と単位を書いた。

#### G-16 使っていない変数と、不要なコメント（R-39）【向こうのチャットで手直し】

- 次の 3 つを削除した。
  - `label_names` の中の `annotations = ...`
  - `final_labels` の中の `info_image = ...`
  - `return` の後の `#print(len(labels)) 52`
- import の前に付けていた、関数名のコメント（`#load_project()`、`#final_labels()`）も削除した。import は、ファイルの先頭にまとめて書くだけでよい。
- 理由：使わない変数は、読む人に「どこかで使うのか」と思わせる。`return` の後の行は実行されない。

### アルゴリズムの修正

#### A-10 中身が重複し、呼ぶとエラーになる関数 `creage_table`（R-37）【向こうのチャットで手直し】

- 修正前：

  ```python
  def creage_table(calc:pd.DataFrame)->tuple[pd.DataFrame,pd.DataFrame]:
      per_image = calc.groupby("study_id").agg(...)
  ```

- 対応：関数ごと削除した。
- 理由：
  - 列名が `study_id` になっている（正しくは `study_uid`）。このため、呼ぶと `KeyError` で止まる。
  - 中身は、`final_labels` の後半と同じである。同じ処理を 2 か所に書くと、片方だけ直して食い違う原因になる。
  - 関数名もつづりが違う（`create` → `creage`）。

#### A-11 データの前提をプログラムで確かめる（R-40）【向こうのチャットで手直し】

- 追加 1：1 枚の画像に 2 種類の最終ラベルが付いていたら、エラーで止める。

  ```python
  n_classes = calc.groupby("study_uid")["final_class"].nunique()   # 画像ごとの種類の数
  if (n_classes > 1).any():
      raise ValueError(...)
  ```

  - `groupby("final_class", "first")` は最初の値しか見ない。このため、前提が崩れていても気づけない。
  - 実データでは 0 件だが、こうして確かめておくと、前提が崩れたときに分かる。
- 追加 2：最終ラベルが 0 件のときも、列名のある空の表を返す。

  ```python
  calc = pd.DataFrame(rows, columns=["study_uid", "final_class", "x", "y", "w", "h"])
  ```

  - `rows` が空だと、`pd.DataFrame(rows)` は列のない表になる。このため、次の `groupby("study_uid")` で `KeyError` になる。
  - `columns=` を指定すると、空でも列ができる（テスト用の小さな JSON で起きうる）。

#### A-12 読影者の人数を数える `reader_counts` の追加（R-41）【向こうのチャットで追加】

- これは**ユーザーではなく、向こうのチャットが書いた関数**である。
- 役割：画像ごとに、Team 1・Team 2・Team 2a の注釈を付けた人（`createdById`）の**種類の数**を数える。R-33・R-34 で、1 人読影と複数人読影を分けて評価するために使う。
- 使っている書き方：

  ```python
  from collections import defaultdict
  readers = defaultdict(set)            # 初めてのキーには、空の set が自動で用意される
  readers[uid].add(ann["createdById"])  # set は同じ値を 2 回入れても 1 つにまとまる
  n = len(readers[uid])                 # → 読影者の人数（重複なし）
  ```

  - 同じ読影者が 1 枚に BBox を 2 つ描くと、注釈は 2 件になる。`set` で重複を除くので、人数は 1 人と数えられる。

### 書き方のメモ（手直しの版で使われているもの）

- **定数は大文字で、ファイルの先頭にまとめる。**
  - 例：`FINAL_GROUP = "Calculated"`、`READER_GROUPS = ("Team 1", "Team 2", "Team 2a")`、`POSITIVE_CLASS = "Lung Opacity"`
  - 同じ文字列を何か所にも書かないので、つづりの誤りを防げる。
- **名前の先頭の `_` は、「このファイルの中だけで使う」という印である。**
  - 例：`_annotations(project)` は `project["datasets"][0]["annotations"]` を返すだけの関数で、3 つの関数で共通に使う。
  - Python の決まりではなく、慣習である。外からも呼べるが、呼ばない前提を示す。
- **`from __future__ import annotations`** は、型ヒントの新しい書き方（`str | Path` など）を、古い版の Python でも使えるようにするための 1 行である。名前は似ているが、`annotations.py` のアノテーションとは関係ない。

### 未決の事項（方針は「卒業研究コード修正」で決める）

- **Q-38：読影者の人数の扱い。** 3 人以上の画像は 4,616 枚（3 人：4,602、4 人：14）で、公式の説明の「3 人で読んだ画像 4,527 例」と合わない。tables.py を作るときに、次のどちらにするかを決める。
  - 人数をそのまま列にする
  - 「複数人読影（2 人以上）」にまとめる

### これまでの項目の状態（2026-12-08 時点）

| 番号 | 内容 | 状態 |
|---|---|---|
| G-01〜G-06 | （前の節を参照） | 済 |
| G-07 | 型ヒントを中身に合わせる | G-15 で手直し済み |
| G-08 | 関数の途中のメモは `#` で書く | 済 |
| G-09 | 名前の付け方（PEP 8） | 済（手直しで残りを削除） |
| G-10〜G-12 | （前の節を参照） | 済 |
| G-13 | 同じ式を繰り返さない・つづり・docstring・import | 済（docstring は G-15 で手直し） |
| G-14 | 変数名を中身に合わせる | 済（残りは G-16 で手直し） |
| G-15 | 型ヒントと docstring の return | 向こうのチャットで手直し済み |
| G-16 | 使っていない変数・不要なコメント | 向こうのチャットで手直し済み |
| A-01〜A-09 | （前の節を参照） | 済 |
| A-10 | 重複した関数 `creage_table` を削除 | 向こうのチャットで手直し済み |
| A-11 | データの前提を確かめる・空の表にも列を付ける | 向こうのチャットで手直し済み |
| A-12 | `reader_counts` の追加 | 向こうのチャットで追加済み |

---

## 2026-12-08（2） ユーザーが手で反映した annotations.py の確認

向こうのチャットの手直し（コミット `20b6d51`）を見ながら、ユーザーが自分の annotations.py に手で反映した。その版を、このチャットで実データとテスト（`tests/test_annotations.py`）で確かめた。

- 送ってもらった時点では、テスト 6 件のうち 4 件が失敗した。
- 次の G-17、A-13〜A-15 を直したあと、ユーザーの環境でテスト 6 件が通った（ユーザーが報告）。
- 冒頭の説明（モジュールの docstring）は、ユーザーの判断で入れていない。動作には影響しない。

### 文法の修正

#### G-17 名前のつづりの誤り【済】

| 場所 | 修正前 | 修正後 | 起きること |
|---|---|---|---|
| `final_labels` の for 文 | `_annotations(proeject)` | `_annotations(project)` | `NameError: name 'proeject' is not defined` で止まる |
| 関数名 | `render_counts` | `reader_counts` | テストが `reader_counts` を呼ぶので `AttributeError`。render（描く）ではなく reader（読影者） |
| `reader_counts` の引数 | `pfoject` | `project` | A-15 を参照 |

### アルゴリズムの修正

#### A-13 `pd.DataFrame(rows, columns=...)` は、指定した列だけを残す【済】

- 修正前：`calc = pd.DataFrame(rows, columns=BOX_COLUMNS)`
- 修正後：`calc = pd.DataFrame(rows, columns=["study_uid", "final_class", "x", "y", "w", "h"])`
- 理由：
  - `BOX_COLUMNS` は `["study_uid", "x", "y", "w", "h"]` で、`final_class` が入っていない。
  - `columns=` を指定すると、**指定した列だけが残り、ほかの列は捨てられる**。このため、`final_class` のない表になり、次の `groupby(...)["final_class"]` で `KeyError: 'Column not found: final_class'` になる（実際に試した）。
  - `BOX_COLUMNS` は、最後に BBox の表（`boxes`）を作るときだけに使う。`calc`（6 列）と `boxes`（5 列）は列が違うので、同じ定数は使えない。

#### A-14 比べる向きの誤り `< 1` → `> 1`【済】

- 修正前：`if (n_classes < 1).any():`
- 修正後：`if (n_classes > 1).any():`
- 理由：
  - `nunique()` は種類の数なので、どの画像でも 1 以上である。`< 1` は決して成り立たず、**このチェックは一度も働かない**。
  - 1 枚に 2 種類の最終ラベルを付けた表で試すと、`nunique` は 2 で、`< 1` は `False`、`> 1` は `True` だった。
  - エラーにならないので気づきにくい。テスト `test_conflicting_final_labels_are_an_error` が、この誤りを見つける。

#### A-15 引数名の誤りで、グローバル変数を使ってしまう【済】

- 修正前：

  ```python
  def render_counts(pfoject: dict, labels: ...) -> pd.DataFrame:
      for ann in _annotations(project):   # 引数は pfoject なのに project を使っている
  ```

- 修正後：引数名を `project` にそろえる。
- 理由：
  - 関数の中で、引数にない名前を使うと、Python はファイル全体の変数（**グローバル変数**）を探しに行く。

    | 実行の仕方 | 結果 |
    |---|---|
    | ほかのファイルから `import` して呼ぶ（テスト、将来の tables.py） | `project` が見つからず `NameError` |
    | `python -m gradresearch2.data.annotations` で直接実行して呼ぶ | `if __name__ == "__main__":` の中の `project` を**勝手に使って動いてしまう**（試すと 30,000 枚分の結果が返った） |

  - 「自分で試すと動くのに、ほかから呼ぶと止まる」状態になる。引数の名前と、関数の中で使う名前を必ずそろえる。

### まだ反映を確かめていない項目（テストでは見つからない）

| 番号 | 内容 | 状態 |
|---|---|---|
| G-16 | `info_image`、`annotations`（`final_labels` の 47・48 行目）と、`return` の後の `#print(len(labels)) 52` の削除 | 未確認（送ってもらった版には残っていた） |
| A-10 | `creage_table` の削除（列名 `study_id` で、呼ぶとエラー） | 未確認（送ってもらった版には残っていた） |
| — | `load_project` の docstring（`path(str | Path)`、return の名前）、`final_labels` の docstring の return、`from  pathlib` の空白 2 つ | 任意 |

### 書き方のメモ

- **関数の定義の順番：** `_annotations` を `final_labels` より後ろに定義しても動く。関数の中の名前は、**関数を呼んだときに**探されるためである。ファイルを読み込んだ時点では探されない。読みやすさのため、使う関数より前に置くことが多い。

### 作業手順のメモ（git）

ユーザーの PC では、`git pull` が反映されず、テストが 24 件（取り込む前の数）しか実行されていなかった。原因と対処は次のとおりである。

- **原因：** 自分で作った `src/gradresearch2/data/annotations.py` が、git に登録されていないファイル（untracked）として残っていた。取り込むコミットが同じ場所に `annotations.py` を**新しく追加する**ため、git が上書きを避けて止まった。

  ```
  error: The following untracked working tree files would be overwritten by merge:
          src/gradresearch2/data/annotations.py
  ```

- **`git checkout -- <ファイル>` が使えなかった理由：** このコマンドは、git に**登録済み**のファイルを元に戻すものである。登録されていないファイルには `pathspec '...' did not match any file(s) known to git` になる。
- **対処：**
  1. 自分のファイルを、リポジトリの外へ**移動**した（コピーでは元のファイルが残るので、だめ）。
  2. `git pull origin claude/great-babbage-7k1yb4` を実行した。
  3. `pip install -e ".[dev]"` を実行した。
  4. `python -m pytest -q` で 30 件が通った。
- **確かめ方：** テストの件数で、取り込めたかがわかる。

  | 状態 | 件数 |
  |---|---|
  | 取り込む前（`4883d2e`） | 24 件 |
  | 取り込んだ後（`20b6d51`） | 30 件（`test_annotations.py` の 6 件が増える） |

- **これからの注意：** 向こうのチャットがプッシュするファイルと同じ名前のファイルを、手元で新しく作っていると、同じことが起きる。自分の版は、別の名前かリポジトリの外で書くとよい。

### これまでの項目の状態（2026-12-08 時点）

| 番号 | 内容 | 状態 |
|---|---|---|
| G-01〜G-15 | （前の節を参照） | 済 |
| G-16 | 使っていない変数・不要なコメント | プッシュ済みの版は済。ユーザーの版は未確認 |
| G-17 | 名前のつづり（`proeject`、`render_counts`、`pfoject`） | 済 |
| A-01〜A-09、A-11、A-12 | （前の節を参照） | 済 |
| A-10 | `creage_table` の削除 | プッシュ済みの版は済。ユーザーの版は未確認 |
| A-13 | `columns=` は指定した列だけを残す | 済 |
| A-14 | 比べる向き `> 1` | 済 |
| A-15 | 引数名の誤りでグローバル変数を使う | 済 |

---

## 2026-12-08（3） 前の節の訂正：G-17、A-13〜A-15 はまだ直っていない

### 訂正

前の節（2026-12-08（2））で、G-17、A-13、A-14、A-15 を「済」とした。これは誤りである。

- 「テスト 6 件が通った」のは、向こうのチャットがプッシュした版（`20b6d51`）でテストした結果だった。ユーザーの版の結果ではなかった。
- その後ユーザーが自分の版でテストすると、`ImportError` で止まった（下の G-18）。
- 添付された版は、最初に送ってもらった版と中身が同じだった（比べて確かめた）。① 〜 ④ はまだ直っていない。

### 文法の修正

#### G-18 ファイル名の誤り `annotation.py` → `annotations.py`【未対応】

- 起きたこと：

  ```
  tests\test_annotations.py:9: in <module>
      from gradresearch2.data import annotations as A
  E   ImportError: cannot import name 'annotations' from 'gradresearch2.data'
  ```

- 原因：
  - 自分の版を `annotation.py`（s なし）という名前で保存していた。
  - Python の `import` は、**ファイル名をそのままモジュール名として**探す。テストは `annotations` を読み込もうとするので、`annotation.py` があっても見つからない。
  - プッシュ済みの `annotations.py` を移動した後なので、`annotations.py` という名前のファイルが 1 つもなかった。
  - こちらで、`annotation.py` という名前にすると同じ `ImportError` になることを再現した。
- 直し方：`src/gradresearch2/data/annotations.py`（s あり）という名前で保存する。
- 名前を直すと、テストは 6 件中 4 件が失敗する（こちらで確かめた）。G-17、A-13〜A-15 を直せば、6 件すべて通る。

### 状態の訂正

| 番号 | 内容 | 状態 |
|---|---|---|
| G-17 | 名前のつづり（`proeject`、`render_counts`、`pfoject`） | 済 → **未対応** |
| G-18 | ファイル名 `annotation.py` → `annotations.py` | **未対応** |
| A-13 | `columns=` は指定した列だけを残す | 済 → **未対応** |
| A-14 | 比べる向き `< 1` → `> 1` | 済 → **未対応** |
| A-15 | 引数名の誤りでグローバル変数を使う | 済 → **未対応** |
| G-16、A-10 | 使っていない変数・`creage_table` の削除 | 未確認 → **未対応**（添付の版に残っている） |

---

## 2026-12-08（4） ユーザーの版でテストが通った

ファイル名を `annotations.py` に直し、G-17、A-13〜A-15 を直した。そのうえで、ユーザーが自分の版で `python -m pytest -q tests/test_annotations.py` を実行し、テストが通った（ユーザーが報告）。

`tests/test_annotations.py` の 6 件で、次の 5 つが直っていることを確かめられる。

| 番号 | 内容 | どのテストで確かめられるか | 状態 |
|---|---|---|---|
| G-17 | 名前のつづり（`proeject`、`render_counts`、`pfoject`） | `final_labels` を呼ぶ 3 件と、`test_reader_counts_counts_distinct_readers` | **済** |
| G-18 | ファイル名 `annotations.py` | すべて（読み込めないと 1 件も実行されない） | **済** |
| A-13 | `calc` の列に `final_class` を入れる | `final_labels` を呼ぶ 3 件 | **済** |
| A-14 | 比べる向き `> 1` | `test_conflicting_final_labels_are_an_error` | **済** |
| A-15 | 引数名を `project` にそろえる | `test_reader_counts_counts_distinct_readers`（import して呼ぶので、グローバル変数に頼ると `NameError`） | **済** |

テストでは確かめられない G-16（使っていない変数・不要なコメント）と、A-10（`creage_table` の削除）は、未確認のままである。

### 学んだこと（annotations.py 全体を通して）

- **テストは、自分の目で確かめるより確実である。**
  - A-14 の `< 1` はエラーにならず、実データで動かしても結果は同じに見えた。
  - A-15 のグローバル変数の問題は、直接実行すると動いてしまった。
  - どちらも、テストで初めて見つかった。
- **ファイル名・関数名・引数名のつづりは、テストや呼び出し側と完全に一致させる。** 1 文字の違いで `ImportError`、`AttributeError`、`NameError` になる。

---

## 2026-12-23 tables.py（v1〜v8 と、手で書き写した版）

tables.py は、ユーザーが計画に沿って書き、このチャットで 8 回確認しながら直した。その後「卒業研究コード修正」のチャットで手直し（R-42〜R-46、Q-39）を受け、ユーザーがそれを手で書き写した版（R-47 の 6 か所を直した版）で、テスト 40 件がすべて通った（向こうのチャットで確認。実データでも 30,000 行、BBox 11,390 個、患者 12,274 人）。このため、下の項目はすべて**済**である。

### 文法の修正

#### G-19 import の取り違え【済】

- 修正前：`from pathlib import paths`
- 修正後：`from pathlib import Path` と `from gradresearch2 import paths`
- 理由：`pathlib` は標準ライブラリで、`paths` という名前はない（`ImportError`）。`paths` はこのプロジェクトの部品（`gradresearch2/paths.py`）である。`Path` を import し忘れると、`save_as_csv` で `NameError: name 'Path' is not defined` になった。

#### G-20 名前のつづり【済】

| 修正前 | 修正後 | 起きたこと |
|---|---|---|
| `on="study_id"` | `on="study_uid"`（`KEY`） | `KeyError` |
| `finnla` | `fillna` | `AttributeError` |
| `Key` | `KEY` | `NameError`（v6 と、手で書き写した版の 2 回） |
| `table_in_func.clumns` | `.columns` | `AttributeError` |
| `errors="cerce"` | `errors="coerce"` | `ValueError: invalid error value specified` |
| `tabel = merge_and_mark_table(...)` | `table = ...` | 次の行で `table` が見つからない |
| `image.csv` | `images.csv` | 動くが、計画と違うファイル名になる |

- `tabel` は特に気づきにくい。ファイルの最後の `__main__` でも `table` を作っていたので、`python tables.py` と直接実行すると、そちらの `table` が使われて動いてしまった（A-15 と同じ「グローバル変数」の問題）。

#### G-21 `pd.to_numeric` は Series のメソッドではない【済】

- 修正前：`table["age"].to_numeric(errors="coerce")`
- 修正後：`pd.to_numeric(table["age"], errors="coerce")`
- 理由：`to_numeric` は pandas（`pd`）の関数で、列を**引数として渡す**。`fillna`・`astype` のような列のメソッドとは書き方が違う（`AttributeError`）。

#### G-22 表を関数のように呼んでいた【済】

- 修正前：`table()`
- 修正後：`table`
- 理由：DataFrame の後ろに `()` を付けると「呼び出し」になり、`TypeError: 'DataFrame' object is not callable` になる。`()` を付けるのは関数とメソッドだけである。

#### G-23 関数を呼ぶときの引数の数【済】

| 修正前 | 起きたこと | 修正後 |
|---|---|---|
| `check_rows_n()` | `TypeError: missing 2 required positional arguments` | `check_rows_n(table, mapping_table)` |
| `rescale_boxes(boxes, [KEY, "x", "y"])` | `TypeError`（引数は 1 つ） | `rescale_boxes(boxes)` |
| `sort_table(boxes,)` | エラーにならず、`KEY` だけで並ぶ | `sort_table(boxes, [KEY, "x", "y"])` |

- 定義（`def` の行）の引数と、呼ぶ側の引数を見比べる。並べる列は、呼ぶ側で渡さないと初期値（`KEY`）が使われる。

#### G-24 `os.path.join` の結果は文字列である【済】

- 修正前：`out = os.path.join(out_dir, name)` のあとで `out.mkdir(...)` や `out_dir.mkdir(...)`
- 修正後：`out_dir = Path(out_dir)`、`out = out_dir / name`
- 理由：`os.path.join` が返すのは `str` で、`str` に `mkdir` はない（`AttributeError`）。`Path` にそろえれば、`/` でつなげて、`mkdir` も使える。

#### G-25 比較の記号と定数の定義【済】

- 修正前：`age . MAX_AGE`（`MAX_AGE` の定義もなかった）
- 修正後：`age > MAX_AGE` と、ファイルの先頭に `MAX_AGE = 120`
- 理由：`.` は属性を取り出す記号で、比較にならない。定数は、使う前にファイルの先頭で定義する（ないと `NameError`）。

### アルゴリズムの修正

#### A-16 4 つの表をすべて結び付ける【済】

- 修正前：`mapping_table` と `tags_df` だけを結び付けていた。
- 修正後：`mapping_table` をもとにして、`labels_df`、`readers_df`、`tags_df` を順に `merge(on=KEY, how="left", validate="one_to_one")` で結び付ける。
- 理由：
  - `how="left"` で、もとの表（`mapping_table`、30,000 行）の行をすべて残す。最終ラベルのない 316 枚も消えない。
  - `validate="one_to_one"` で、どちらかの表に同じ `study_uid` が 2 回出てきたら止まる。行が増える事故を防ぐ。

#### A-17 空がある列は `int` にできない【済】

- 修正前：`table["target"].astype(int)`
- 修正後：`table["target"].astype("Int64")`
- 理由：
  - 最終ラベルのない画像は `target` が空（NaN）になる。`int` は空を表せないので `IntCastingNaNError` になる。`"Int64"`（大文字の I）は空（`<NA>`）を許す整数である。
  - `n_boxes` と `n_readers` は、空を 0 で埋めてよい（BBox 0 個、読影者 0 人）。`target` を 0 で埋めると「陰性」と区別できなくなるので、埋めない。

#### A-18 `save_as_csv` は、受け取った場所と名前に保存する【済】

- 修正前：`mkdir` したフォルダと `to_csv` の保存先が違う、引数の `out_dir`・`name` を使わず `processed_dir()/images.csv` に保存する、実際と違うパスを返す、などがあった。
- 修正後：

  ```python
  out_dir = Path(out_dir)
  out_dir.mkdir(parents=True, exist_ok=True)
  out = out_dir / name
  table.to_csv(out, index=False)
  return out
  ```

- 理由：同じ関数で `images.csv` と `boxes.csv` の両方を保存するには、場所と名前を引数から使う必要がある。フォルダがないと `to_csv` は `OSError` になるので、保存する前に**同じフォルダ**を作る。

#### A-19 `.copy()` を置く場所【済】

- 修正前：`table["has_final_label"] = table["final_class"].notna().copy()`
- 修正後：関数の最初で `table = table.copy()` とし、そのあとで列を加える。
- 理由：
  - 列の結果（Series）をコピーしても、渡された表に列を加えることは変わらない。呼んだ側の表が書き換わる。
  - コピーが必要なのは、**表を書き換える関数**（`mark_table`、`rescale_boxes`）だけである。読むだけの関数（`check_boxes`）には要らない。

#### A-20 行数は対応表と比べる【済】

- 修正前：`check_rows_n(table, labels_df)`
- 修正後：`check_rows_n(table, mapping_table)`
- 理由：`labels_df` は最終ラベルのある 29,684 行、画像の表は 30,000 行なので、必ず失敗した（`AssertionError`）。「行が増えも減りもしていない」ことを確かめるには、もとにした表と比べる。

#### A-21 BBox は `study_uid`、`x`、`y` の順に並べる【済】

- 修正前：`study_uid` だけ、または `study_uid` と `x` で並べていた。
- 修正後：`sort_table(boxes, [KEY, "x", "y"])`
- 理由：実データでは、同じ画像で `x` が同じ BBox が 15 組あった。`(study_uid, x, y)` なら重複がない。並び順が 1 つに決まると、何度作っても同じ CSV になる（再現性）。

#### A-22 `make_boxes_table` には BBox の表を渡し、`merge_and_mark_table` の外で呼ぶ【済】

- 修正前：`merge_and_mark_table` の中で `boxes_table = make_boxes_table(table)`
- 修正後：外側で順に呼ぶ（リポジトリでは `build_tables` にまとめた）。

  ```python
  table = merge_and_mark_table(mapping_table, labels_df, readers_df, tags_df)
  boxes = make_boxes_table(boxes_df)   # final_labels の 2 つ目の戻り値
  check_boxes(boxes, table)
  ```

- 理由：`table` は 1 行 1 画像の表で、`x`・`y` の列がない（`KeyError: 'x'`）。また、関数の中で作っても `return` しなければ外に出てこない。1 つの関数には 1 つの仕事だけをさせる。

#### A-23 確かめには `assert` ではなく `raise ValueError` を使う【済（リポジトリの版）】

- 修正前：`assert len(boxes) == table["n_boxes"].sum(), "..."`
- 修正後：`if ...: raise ValueError(f"BBox の行数 {len(boxes)} が ... {table['n_boxes'].sum()} と違う")`
- 理由：`assert` は `python -O` で実行すると読み飛ばされる。データの確かめは必ず働く `raise` にする。メッセージに実際の数を入れると、止まったときに原因を探しやすい。リポジトリの版では、画像ごとの BBox の数が `n_boxes` と一致するかも確かめている。

### 残っていてもよいもの（動作に影響しない）

| 内容 | 状態 |
|---|---|
| 使っていない `from gradresearch2 import paths` | 任意 |
| 中身のない `process_exception` | 任意 |
| 重複した `return` | 任意 |
| `__main__` の試しの呼び出し（テストに移してある） | 任意 |

### 学んだこと（tables.py 全体を通して）

- **手で書き写すと、つづりの誤りが入りやすい。** 手直しされた版を書き写した版では、6 か所の誤りでテスト 10 件中 8 件が失敗した。リポジトリの版をそのまま使うときは `git pull`、自分で書き写したときは必ず `python -m pytest -q` を実行する。
- **最初の誤りが、後ろの誤りを隠す。** `clumns` で止まると、その先の `cerce` や `Key` は実行されないので見つからない。静的検査（`pyflakes`）を使うと、未定義の名前をまとめて見つけられる。
- **小さな表で試す。** 3 行（A、B、ラベルのない C）の表で試すと、行数・型・空の扱いをすぐに確かめられた。

---

## 2026-12-24 mapping.py（v1〜v7）

mapping.py は、「卒業研究コード修正」のチャットで決めた方針（2026-12-23）に沿って、ユーザーがステップごとに書いた。このチャットで 7 回確認した。最後の版は、実データで 30,000 行、患者 12,274 人、1 人の最大 75 枚を表示し、`check_mapping` は 0 件・重複・形の崩れた `img_id` の 3 つの場合で正しく止まった。ただし、G-34 が残っているので、Python 3.10・3.11 では動かない。

### 文法の修正

#### G-26 `=~` は 1 つの演算子ではない【済】

- 修正前：`datalist =~ datalist.copy()`
- 修正後：この行を削除
- 理由：`=~` は `=` と `~` の 2 つの記号として読まれる。`~` はビットを反転する記号なので、リストに使うと `TypeError: bad operand type for unary ~: 'list'` になる。

#### G-27 `is_unique` は属性で、メソッドではない【済】

- 修正前：`table["study_uid"].is_unique()`
- 修正後：`table["study_uid"].is_unique`、または `table["study_uid"].duplicated().sum()`
- 理由：`is_unique` はすでに `True` / `False` の値なので、`()` を付けると `TypeError: 'bool' object is not callable` になる（tables.py の G-22 と同じ「値を呼び出す」誤り）。

#### G-28 `.str` は列（Series）にしか使えない【済】

- 修正前：`table.str.fullmatch(...)`
- 修正後：`table["nih_img_id"].str.fullmatch(...)`
- 理由：DataFrame には `.str` がない（`AttributeError`）。どの列を確かめるかを指定する。

#### G-29 正規表現の `\` と `/`【済】

- 修正前：`r"d{8}_/d{3}/.png"`
- 修正後：`r"\d{8}_\d{3}\.png"`
- 理由：`\d` は「数字 1 文字」、`\.` は「ピリオドそのもの」である。`/` は特別な意味のない文字で、`d` だけだと文字の d そのものになる。誤った版は、正しい `img_id` にも False を返した（正しいデータで止まる）。v2 では先頭の `d` だけ `\` が抜けていた。

#### G-30 `[[列名, 列名]]` は DataFrame の書き方である【済】

- 修正前：`datalist[["img_id", "StudyInstanceUID"]]`、`datalist[:len(datalist)][[...]]`
- 修正後：この行を削除（使うキーは、ループの中の辞書で選んでいる）
- 理由：リストの `[]` に書けるのは番号か範囲だけで、`TypeError: list indices must be integers or slices, not list` になる。`datalist[:len(datalist)]` は元と同じリストである。

#### G-31 文字列の切り出しの向き【済】

| 修正前 | 結果 |
|---|---|
| `value["img_id"][-8:]` | `"_000.png"`（後ろから 8 文字） |
| `value["img_id"][len(value)-8:]` | `len(value)` は辞書のキーの数（実データで 11）なので `[3:]` になり `"12773_000.png"` |
| `value["img_id"][8:]` | `"_000.png"`（8 番目から最後まで） |
| `value["img_id"][7:]` | `"3_000.png"` |
| **`value["img_id"][:8]`** | **`"00012773"`（最初から 8 番目の手前まで）** |

- `[始め:終わり]` で、コロンの左が始め、右が終わりである。番号は 0 から数え、終わりの番号の文字は含まない。数字を変えても、コロンが数字の右にある限り「そこから最後まで」になる。

#### G-32 名前のつづり【済】

| 修正前 | 修正後 | 起きたこと |
|---|---|---|
| `"nig_img_id"` | `"nih_img_id"` | 右側では `KeyError`、左側では計画と違う列名になる |
| `value["StudiyInstanceUID"]` | `value["StudyInstanceUID"]` | `KeyError` |
| `value["image_id"]` | `value["img_id"]` | `KeyError` |
| `FINAL_GROUP = "Calculated"` | 削除 | annotations.py の定数で、使っていない |

#### G-33 `len()` に何も渡していない【済】

- 修正前：`print(f"行数:{len()}")`
- 修正後：`print(f"行数:{len(df)}")`
- 理由：`len()` は渡したものの長さを返す関数で、`TypeError: len() takes exactly one argument (0 given)` になる。

#### G-34 f-string の中で、外側と同じ `"` を使う【未対応】

- 修正前：`print(f"患者の数:{df["patient_id"].nunique()}")`（50・51 行目）
- 修正後：`print(f"患者の数:{df['patient_id'].nunique()}")`
- 理由：外側と同じ `"` を `{}` の中で使えるのは Python 3.12 からである。このリポジトリは 3.10 以上が対象（`pyproject.toml` の `requires-python = ">=3.10"`）で、Python 3.11 で試すと `SyntaxError: f-string: unmatched '['` になり、ファイルを読み込めなかった。3.12 と 3.13 では動く。v1 の `check_mapping` でも同じ誤りがあり、そちらは直っている。

### アルゴリズムの修正

#### A-24 JSON の一番外側の型を確かめる【済】

- 内容：対応表の JSON は、annotations の JSON（辞書）と違い、全体が 30,000 件のリストである。`load_mapping` で `isinstance(jsonfile, list)` を確かめ、違えば `ValueError` で止める。最初の版から正しく書けていた。

#### A-25 JSON のキーと、表の列名を区別する【済】

- 修正前：辞書の右側で `value["study_uid"]`・`value["patient_id"]`、`check_mapping` で `table["img_id"]`・`table["image_id"]` を読んでいた。
- 修正後：

  | JSON のキー（辞書の右側） | 表の列名（辞書の左側。`check_mapping` で使う） |
  |---|---|
  | `StudyInstanceUID` | `study_uid` |
  | `img_id` | `nih_img_id` |
  | （なし。`img_id[:8]` から作る） | `patient_id` |

- 理由：`create_dataframe` の中は JSON の 1 件を読み、`check_mapping` は作った表を読む。名前を変える境目は、辞書の左右である。列名は tables.py の `KEY`（`study_uid`）とそろえないと、`merge` で `KeyError` になる。

#### A-26 `append` したあとに `clear()` すると、リストの中も空になる【済】

- 修正前：`rows.append(dictionary)` のあとに `dictionary.clear()`
- 修正後：`clear()` を削除
- 理由：`append` は辞書のコピーではなく、辞書そのものをリストに入れる。そのあとで `clear()` すると、リストの中の辞書も空になる（試すと `[{}, {}]`）。ループの中で `dictionary = {...}` と書くたびに新しい辞書が作られるので、`clear()` は不要である。

#### A-27 受け取ったデータを書き換えない【済】

- 修正前：`value["patient_id"] = value["img_id"][:8]` のあとで、辞書に `value["patient_id"]` を入れていた。
- 修正後：`"patient_id": value["img_id"][:8]` と、辞書の右側で直接計算する。
- 理由：
  - 修正前の書き方は、`load_mapping` が返したリストの各件に `patient_id` を書き足していた（実データで確かめた）。
  - リストの `.copy()` は**浅いコピー**で、入れ物のリストだけが新しくなり、中の辞書は元と同じものである。このため `.copy()` では元のデータを守れない。

    ```python
    a = [{"k": 1}]
    b = a.copy()
    b[0]["k"] = 2
    print(a)   # [{'k': 2}]
    ```

  - 書き換え自体をやめれば、コピーも要らない。

#### A-28 重複の確かめの向きと、文に入れるもの【済】

- 修正前：`if table["study_uid"].is_unique():`（向きが逆で、正しいデータで止まる）、文に `{table["study_uid"]}`（30,000 行の列全体）
- 修正後：

  ```python
  n_dup = table["study_uid"].duplicated().sum()
  if n_dup > 0:
      raise ValueError(f"study_uidが{n_dup}個重複している。")
  ```

- 理由：`is_unique` は重複が**ない**とき `True` である。文には、列全体ではなく、原因を探す手がかりになる件数を入れる。v2 の `if not ... == 0:` も正しく動いたが、否定が二重で読みにくかった。

#### A-29 0 件のときも正しい文で止める【済】

- 修正前：`pd.DataFrame(rows)`、0 件の確かめより前に `table["study_uid"]` を読んでいた。
- 修正後：`pd.DataFrame(rows, columns=["study_uid", "patient_id", "nih_img_id"])`、0 件の確かめを最初に置く。
- 理由：`rows` が空だと、`pd.DataFrame(rows)` は列が 1 つもない表を作る。その表で `table["study_uid"]` を読むと、「データが空」ではなく `KeyError: 'study_uid'` で止まった。確かめは「前提が成り立っているか」から順に並べる（0 件でない → 重複がない → 形が正しい）。

#### A-30 患者の数は `nunique()` で数える【済】

- 修正前：`print(f"患者の数:{len(df)}")`（30,000。画像の数）
- 修正後：`df["patient_id"].nunique()`（12,274）
- 理由：1 人の患者が複数の画像を持つので、行数は患者の数ではない。値の種類の数を数える。1 人の最大枚数は `df["patient_id"].value_counts()` の最大の値（75）である。

### 学んだこと（mapping.py 全体を通して）

- **データの入れ物の形を、まず確かめる。** リストか辞書か、DataFrame か Series かで、使える書き方が違う（G-28、G-30）。
- **「どこの名前か」を意識する。** JSON のキー、表の列名、変数名、関数名は、それぞれ別のものである（A-25）。
- **リストや辞書は「同じものを指す」ことがある。** `append` したもの、浅いコピーしたものは、元と同じ中身を指している（A-26、A-27）。
- **確かめの関数は、止まるべき場合をすべて試す。** 0 件・重複・形の崩れの 3 つを小さな表で試して、それぞれが正しい文で止まることを確かめた（A-29 は、0 件を試して初めて見つかった）。

---

## 2026-12-24（2） mapping.py の最終確認の結果

「卒業研究コード修正」のチャットで最終確認を受け、graduationResearch2 にプッシュされた（R-48〜R-50、テスト 10 件を追加、全 50 件成功）。

| 番号 | 内容 | 状態 |
|---|---|---|
| G-34 | f-string の中の `"` → `'` | **済（リポジトリの版）**。添付した版は直す前のものだったので、向こうのチャットで直した（R-48）。手元の版は `git pull` で最新にする |
| — | `img_id` が空（None）だと、`.str.fullmatch` の結果が空（NA）になり、`.all()` が NA を飛ばすので、崩れていても通ってしまう | 向こうのチャットで対応済（R-49）。空の値は「True でも False でもない」ので、`.all()` などで集計する前に `fillna(False)` などで扱いを決める |
