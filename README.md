# PowerPlatform-PowerAutomate-DataverseWebAPI-TableDefinition

---

Dataverse のテーブルの定義書を CSV で作成するクラウドフロー

列ごとに、表示名、論理名、型、必須かどうか、最大の長さ、参照先、選択肢などを 1 行にまとめます。

## パッケージ

| ファイル | 内容 |
|---|---|
| `Solutions/TableDefinisions_3_0_0_0.zip` | ソリューション `TableDefinitions` (アンマネージド)。通常はこちらを使う |
| `Solutions/src/` | 上のソリューションのソース。`pac solution pack` でパッケージに戻せる |
| `Solutions/TableDefinisions_2_0_0_0.zip` | 以前のバージョン。HTTP with Microsoft Entra ID で Dataverse Web API を呼び出す。サンプルのテーブル `ya_customer` を含む |
| `Solutions/GetTableDefinitions_1_0_0_0.zip` | 最初のバージョン。フロー `GetDefinitions` で 1 つのテーブルを調べる |
| `Flows/RetrieveAllTableDefinitions_20241119111509.zip` | 2.0.0.0 の `RetrieveAllTableDefinitions` を、ソリューションに入れる前の単体のフロー |

ソリューションの一意の名前は、以前のバージョンから更新できるように `TableDefinisions` のままです。

`FlowResults` と `Images` は、以前のバージョンの実行結果と画面です。

## 導入の手順

1. インポート先の環境に、Microsoft Dataverse と Office 365 Outlook の接続を作ります。
2. `Solutions/TableDefinisions_3_0_0_0.zip` をインポートし、接続参照に接続を割り当てます。
3. フローの失敗をメールで受け取る場合は、環境変数 `TableDefinitions 管理者のメール` に宛先を設定します。既定値の「なし」では通知しません。
4. 2 つのフローがオンになっていることを確認します。

Microsoft Dataverse は Premium コネクタです。フローがある環境のテーブルを調べます。

## 使い方

| フロー | 用途 |
|---|---|
| `RetrieveAllTableDefinitions` | 接頭辞が一致するすべてのテーブルを調べる |
| `RetrieveTableDefinition` | 1 つのテーブルを調べる。`RetrieveAllTableDefinitions` を呼び出す |

### RetrieveAllTableDefinitions の入力

`Prefix` と `LogicalName` のどちらかを指定します。

| 名前 | 内容 |
|---|---|
| `Prefix` | テーブルの論理名の接頭辞 (`ya_` など) |
| `LogicalName` | 1 つのテーブルを調べるときの論理名。指定すると、`Prefix` は使わない |
| `IncludeSystemColumns` | [はい] にすると、`createdon` などのシステムの列を含める。省略すると、カスタム列、主キー、プライマリ列だけを調べる |

`account` などの標準のテーブルを調べるときは、`IncludeSystemColumns` を [はい] にします。

### RetrieveTableDefinition の入力

| 名前 | 内容 |
|---|---|
| `SchemaName` | テーブルのスキーマ名または論理名 (`ya_Customer` など)。必須 |
| `IncludeSystemColumns` | `RetrieveAllTableDefinitions` と同じ |

### 出力

| 名前 | 内容 |
|---|---|
| `csv` | 定義書。見出しの行がある CSV |
| `definitions` | 定義書。JSON の文字列 |
| `tablecount` | テーブルの数。`RetrieveAllTableDefinitions` だけが返す |
| `columncount` | 列の数 |
| `message` | 失敗したときの理由。成功したときは空 |

### 定義書の項目

| 項目 | 内容 |
|---|---|
| テーブル表示名、テーブル論理名 | 列があるテーブル |
| 列の表示名、列の論理名、スキーマ名 | 列の名前 |
| 型 | 「1 行テキスト」「選択肢」「参照」など |
| 必須 | 「任意」「推奨」「必須」「システム必須」のどれか |
| キー | 主キーまたはプライマリ列のときだけ入る |
| 最大の長さ、最小値、最大値、小数点以下の桁数、書式 | 型に応じて入る |
| 参照先 | 参照の列が参照するテーブルの論理名 |
| 選択肢 | `0:男 / 1:女` のように、値とラベルを並べる |
| カスタム | カスタム列のときは「はい」 |
| 説明 | 列の説明 |

### CSV ファイルに保存する例

呼び出し元のフローに、OneDrive for Business か SharePoint の [ファイルの作成] を追加し、[ファイル コンテンツ] に次の式を指定します。先頭に BOM を付けると、Excel で開いたときに文字化けしません。`RetrieveAllTableDefinitions` は、このフローを呼び出すアクションの名前に置き換えます。

```text
concat(decodeUriComponent('%EF%BB%BF'), outputs('RetrieveAllTableDefinitions')?['body/csv'])
```

## 2.0.0.0 からの変更

- 出力を、定義書の形に変えました。以前の出力 `allattributes` と `definition` は返しません。これらを使っているアプリやフローは、更新の前に修正してください。
- Dataverse コネクタで定義を取得するようにしました。HTTP with Microsoft Entra ID の接続と、フローに書かれていた環境の URL は不要です。
- 入力 `CollectionSchemaName` をなくしました。
- フローが失敗したときに、理由を返し、指定した宛先にメールで通知するようにしました。
- 1 文字だった変数の名前をなくしました。

---

Copyright (c) 2024 YA-androidapp(https://github.com/yzkn) All rights reserved.
