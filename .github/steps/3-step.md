## ステップ3: Gitの履歴を確認する

ゲームがGitで管理されるようになりました。次は、どんな変更が、いつ、誰によって行われたのかを確認する方法を学びましょう。

### 📖 理論: Gitの履歴を理解する

Gitはコミットを通じてプロジェクトの完全な履歴を管理します。各コミットには次の情報が含まれます。

- **一意なハッシュID**: 履歴内でコミットを特定するためのID。
- **親コミット**: 直前のコミットへの参照。これによりコミットが連なります。
- **作成者情報**: 変更を行った人。
- **タイムスタンプ**: 変更が適用された日時。
- **コミットメッセージ**: コミットに含まれる変更の説明。

また、`HEAD`ポインターは、プロジェクトの履歴上で現在どの位置にいるかを示す特別なラベルです。プロジェクトの履歴は、次の図のようになっているはずです。

```mermaid
---
config:
  theme: 'forest'
---
gitGraph
   commit id: "9c6ef8a Initial commit"
   commit id: "16ac970 Start game documentation"
   commit id: "762ac02 Start developer docs" tag: "HEAD"
```

### よく使うGitコマンドは？

履歴の見方は人それぞれです。コミュニティによって多くの表示方法が用意されています。よく使うコマンドとオプションをいくつか紹介します。

- `git log`: プロジェクトの詳細な履歴を表示します。
  - `git log --oneline`: 詳細を省略して、コミットを1行ずつ表示します。
  - `git log --graph`: 分岐した履歴を確認するのに便利な図を表示します。
- `git checkout`: 履歴内の別の時点に移動します（作業ディレクトリのファイルが変更されます）。

### ⌨️ アクティビティ1: CLIで履歴を確認する

1. コミット履歴の詳細を表示します。

   ```bash
   git log
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/87e2aa43-7270-4163-a9e6-5ed5f4f1ed63"/>

1. コミットを1行ずつ表示します。

   ```bash
   git log --oneline
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/b49a6352-4233-4903-9254-18eaec569895"/>

1. コミット履歴全体を図で表示します。

   ```bash
   git log --graph --oneline
   ```

   > 🪧 **注**: 履歴が長くなる次のステップでは、より興味深い図になります。

1. `Initial commit`の**Commit ID**をコピーします。長い形式でも短い形式でも使えます。

1. コピーしたIDを使って、以前のバージョンに切り替えます。

   ```bash
   git checkout <commit id>
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/4d0f6660-e689-47a2-874e-c3d71b32975b"/><br/>

   🪧 `README.md`ファイルがなくなったことを確認してください。

   <img width="350px" src="https://github.com/user-attachments/assets/65091c64-3bef-47ad-a4ff-82f3260aa903"/>

1. `main`ブランチの最新コミットに戻ります。`README.md`ファイルが戻ってきます。🧐

   ```bash
   git checkout main
   ```

   <img width="350px" src="https://github.com/user-attachments/assets/5814f14b-fbf5-4090-90f6-32f815f8b773"/><br/>

   <img width="350px" src="https://github.com/user-attachments/assets/fd673876-ca3b-4184-9f7f-c4bf3ae388a6"/>

### ⌨️ アクティビティ2: VS Codeで履歴を確認する

1. 左側のナビゲーションで**ソース管理**タブを開きます。

1. **変更**の見出しを右クリックし、**グラフ**を有効にします。

   <img width="350px" src="https://github.com/user-attachments/assets/c5bfb32d-198a-4baa-9ae5-156ee283256c"/>

1. **グラフ**パネルを確認します。最近のコミットが時系列で表示されています。

   <img width="350px" src="https://github.com/user-attachments/assets/860f780f-98ca-4c0e-bb0f-e7d65fb84a67"/><br/>

1. コミット名をクリックして、そのコミットで変更されたファイルの一覧を展開します。

   <img width="350px" src="https://github.com/user-attachments/assets/42310a18-84a4-4dca-8f45-18d589e187c0"/>

1. Gitの履歴を確認できたら、Monaが作業を確認します。少し待ってコメントを確認しましょう。進捗状況と次のステップが返信されます。

<details>
<summary>うまくいかない場合 🤷</summary><br/>

- 履歴の表示に使えるオプションは、`git log --help`で確認できます。

</details>
