## ステップ2: 最初のリポジトリを作る

サンプルプロジェクトを確認し、Gitに自分の情報を設定できました。次はゲームをバージョン管理しましょう！

### 📖 理論: Gitのワークフロー

Gitのワークフローには、主に3つの領域があります。

- **作業ディレクトリ**: 変更を加えるプロジェクトファイルが置かれている場所。
- **ステージングエリア（インデックス）**: 履歴に保存する変更をまとめて準備する場所。
- **リポジトリ**: プロジェクトの開発履歴を永続的に記録する場所。

```mermaid
graph LR
  A[Working Directory] -->|git add| B[Staging Area]
  B -->|git commit| C[Repository]
  C -->|git checkout| A
```

### よく使うGitコマンドは？

Gitには多くの操作がありますが、ローカルプロジェクトでよく使うコマンドを紹介します。

- `git init`: 新しいリポジトリを作成して、バージョン管理を開始します。
- `git add`: 関連する変更をステージングエリアにまとめ、履歴に「コミット」する準備をします。
- `git commit`: ステージングエリアの変更をプロジェクトの履歴に保存（「コミット」）します。
  - コミットメッセージ: 変更内容を簡潔に説明し、履歴を分かりやすくするためのメッセージ。
- `git status`: 作業ディレクトリとステージングエリアの現在の状態を表示します。
- `git checkout`: リポジトリの履歴にある別のバージョンに作業ディレクトリを切り替えます。

> [!TIP]
> コミットメッセージを軽視しないでください。明確で簡潔、具体的なメッセージを付けると、履歴が理解しやすくなり、将来のバグ調査にも役立ちます。

### ⌨️ アクティビティ1: プロジェクトのリポジトリを初期化する（CLI）

ゲームにバージョン管理を追加して、現在の状態をコミットしましょう。

1. ターミナルでプロジェクトディレクトリに移動します。

   ```bash
   cd /workspaces/stack-overflown
   ```

1. 新しいGitリポジトリを初期化します。

   ```bash
   git init
   ```

1. リポジトリの状態を確認します。「No commits yet」と表示され、`git add`を使うよう案内されます。

   ```bash
   git status
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/b15dbbde-057c-4508-a9c5-73681cc1ad19"/>

1. ゲームのファイルをステージングエリアに追加します。これはファイルの変更をまとめ、リポジトリの履歴にコミットする準備をする操作です。

   ```bash
   git add src/index.html
   git add src/index.js
   git add src/patterns.js
   git add src/style.css
   ```

   または

   ```bash
   git add src/*
   ```

1. もう一度リポジトリの状態を確認します。各ファイルが`new file`として表示されます。

   ```bash
   git status
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/77780813-7dbc-4aaa-8df8-d11938674b1f"/>

1. 変更をリポジトリの履歴にコミットします。これでプロジェクトの履歴が始まります！:octocat:

   ```bash
   git commit -m "Initial commit"
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/da92ec36-8a89-4e8b-9592-c55e6f09b7af"/>

1. リポジトリの状態を確認します。「working tree clean」は、現在のファイルが履歴の状態と一致していることを意味します。

   ```bash
   git status
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/d5339839-6185-45b6-8535-d268840d4ccc"/>

### ⌨️ アクティビティ2: VS Codeでファイルを編集する

コードエディターからファイルを追加してみましょう。今回はゲームのドキュメントを作成します。

1. エクスプローラーで**新しいファイル...**アイコンをクリックし、`./stack-overflown/`フォルダー内に次の名前のファイルを作成します。

   ```txt
   README.md
   ```

   <img width="350px" src="https://github.com/user-attachments/assets/df391b20-6df5-4195-a03a-55975da30b46"/>

1. ファイルを開き、次の内容を入力します。

   ```md
   # スタックオーバーフローン

   スタックがあふれる前に、落ちてくるブロックを現在のデバッグパターンにそろえよう！⏳
   ```

1. 左側のナビゲーションで**ソース管理**タブを選びます。`README.md`が**変更**欄に表示されます。

   <img width="350px" src="https://github.com/user-attachments/assets/b31a12ac-ef3d-454b-8c94-7146abab0f99"/>

1. ファイルにカーソルを合わせ、プラス記号`+`ボタンをクリックしてステージングエリアに追加します。

   <img width="350px" src="https://github.com/user-attachments/assets/5c2a7e4c-244f-406c-98d3-6e1934d754e7"/>

1. コミットメッセージを入力し、**コミット**ボタンを押します。

   ```txt
   Start game documentation
   ```

   <img width="350px" src="https://github.com/user-attachments/assets/fc80aa05-0f1f-4c68-8e8a-95cd9d41321b"/>

1. 2回目のコミットとして、`README.md`に次の内容も追加します。

   ```md
   ## 開発方法

   - `index.html`: ゲームを表示するコンテナー
   - `index.js`: ゲームの主なロジック
   - `patterns.js`: ゲーム中にそろえるエラーパターン
   - `style.css`: ゲームの書式とスタイル
   ```

1. 変更をステージングし、次のメッセージでコミットします。

   ```txt
   Start developer docs
   ```

   <img width="350px" src="https://github.com/user-attachments/assets/c2301467-c3e7-43fa-95d8-bdaf64ded337"/>

1. 新しいコミットがリポジトリに追加されると、Monaが作業を確認します。少し待ってコメントを確認しましょう。進捗状況と次のステップが返信されます。

<details>
<summary>うまくいかない場合 🤷</summary><br/>

- `git status`に意図しないファイルが表示される場合は、`git restore --staged <filename>`でステージングエリアから取り除けます。

</details>
