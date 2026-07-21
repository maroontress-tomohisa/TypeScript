# JSDoc自動アスタリスク挿入および整形ロジック調査報告書

JSDocコメント入力時に、改行に伴って自動的に先頭のアスタリスク（`*`）が挿入される仕組み、およびその整形ロジックについての調査報告です。

---

## 1. 自動で leading asterisk（先頭アスタリスク）を挿入する仕組み

JSDocコメント内での改行（Enterキー）時に、自動的に先頭に `* ` を挿入するのは、TypeScriptコンパイラやLanguage Service側の処理ではなく、**VS Code（およびMonaco Editor）のエディタ機能**である **`onEnterRules`（改行時ルール）** によって制御されています。

### 具体的な設定箇所
VS Codeの組み込み拡張機能である JavaScript/TypeScript 向け言語設定ファイルに定義されています。

- **ファイル**: `javascript-language-configuration.json` および `typescript-language-configuration.json`
- **設定値 (`onEnterRules`)**:
  以下のような正規表現ルール（Regex）に基づいて、改行時に自動でアスタリスクが補完（appendText）されます。

```json
"onEnterRules": [
  // 1. JSDoc開始の 「/**」 の直後で改行した場合（同じ行に閉じ「*/」がある場合）
  {
    "beforeText": { "pattern": "^\\s*/\\*\\*(?!/)([^\\*]|\\*(?!/))*$" },
    "afterText": { "pattern": "^\\s*\\*/$" },
    "action": {
      "indent": "indentOutdent",
      "appendText": " * "
    }
  },
  // 2. JSDoc開始の 「/**」 の直後で改行した場合（同じ行に閉じ「*/」がない場合）
  {
    "beforeText": { "pattern": "^\\s*/\\*\\*(?!/)([^\\*]|\\*(?!/))*$" },
    "action": {
      "indent": "none",
      "appendText": " * "
    }
  },
  // 3. すでにJSDoc内の行（アスタリスク「*」から始まる行）で改行した場合
  {
    "beforeText": { "pattern": "^(\\t|[ ])*[ ]\\*([ ]([^\\*]|\\*(?!/))*)?$" },
    "action": {
      "indent": "none",
      "appendText": "* "
    }
  },
  // 4. JSDocを抜ける際（閉じ「*/」のみの行）のインデント調整
  {
    "beforeText": { "pattern": "^\\s*\\*/\\s*$" },
    "action": {
      "indent": "none",
      "removeText": 1
    }
  }
]
```

### 挿入の挙動フロー
- ユーザーが `/**` の直後でEnterキーを押すと、ルール2がマッチし、改行後に自動で ` * `（半角スペース + `*` + 半角スペース）を追記してカーソルをその右に配置します。
- さらに、生成された ` * ` の行でEnterキーを押すと、ルール3がマッチし、次の行の先頭に自動で `* ` が補完されます。

---

## 2. TypeScript Language Service側の役割（インデント位置の精密な調整）

VS Codeが上記の `onEnterRules` に基づき自動でアスタリスク（`*`）をテキストとして挿入した直後、**TypeScriptの Language Service** はインデント（空白数）のズレを綺麗に揃えるために整形（フォーマット）を走らせます。

この処理フローの起点と、フォーマットを規定しているコアコードは以下の通りです。

### ① インデント計算の起点
- **ファイル**: `src/services/formatting/smartIndenter.ts`
- **関数**: `getCommentIndent` (ライン 161付近)
- **コード箇所**:
  ```typescript
  const firstNonWhitespaceCharacterCode = sourceFile.text.charCodeAt(startPositionOfLine + character);
  return firstNonWhitespaceCharacterCode === CharacterCodes.asterisk ? column - 1 : column;
  ```
- **説明**: 前の行の先頭文字が `*`（アスタリスク）であった場合、通常位置より 1 文字分左にずらす（`column - 1`）ことで、上の行の `*` と縦の位置を美しく揃える計算を行っています。

### ② 改行時の自動フォーマット実行
- **ファイル**: `src/services/formatting/formatting.ts`
- **関数**: `formatOnEnter` (ライン 160付近)
- **説明**: ユーザーの改行操作によって呼び出され、上記の `getCommentIndent` 等で算出された適切なインデントを適用して自動整形を完了します。

---

## 3. まとめ

JSDocの自動アスタリスク挿入は、エディタ（VS Code）側の **`onEnterRules`** がテキスト挿入を担い、インデントのズレを完璧に揃える仕上げは TypeScript Language Service 側の **`getCommentIndent`** が担うという、**エディタと言語サービスの協調動作**によって実現されています。
