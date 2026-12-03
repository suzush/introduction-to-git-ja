## ステップ4: 変更を比較する

変更を取り消す方法が分かったので、実際にゲームを変更してみましょう。そして、変更をリポジトリの履歴にコミットする**前に**、Gitで変更箇所を確認する方法を学びます。

ファイルの差分を理解することは、作業をレビューし、誤りを見つけるうえで重要です。

### 📖 理論: 差分を理解する

Gitは記号と色を使ってファイルの変更を表示します。

- 緑色の`+`: 追加された行
- 赤色の`-`: 削除された行

例:

```diff
+ 追加された行
- 削除された行
```

> [!TIP]
> 次のコマンドで、Gitの既定の比較色を変更できます。
>
> ```bash
> git config --global color.diff.old yellow
> git config --global color.diff.new blue
> ```

### よく使うGitコマンドは？

`git diff`コマンドは、開発中の状態どうしの差分を表示します。

- `git diff`: 作業ディレクトリとステージングエリアの差分。
- `git diff --staged`: ステージングエリアと直前のコミットの差分。
- `git diff HEAD~1`: 現在のコミットとその1つ前のコミットの差分。

### ⌨️ アクティビティ1: CLIで差分を確認する

ゲームに変更を加え、CLIで差分を表示してみましょう。

1. `src/index.html`を開きます。

1. 20行目付近にあるスコア表示の`info-section`を、次の内容に置き換えます。

   ```txt
   <div class="info-section">
      <h3>現在のスコア</h3>
      <div class="score" id="score">0</div>
      <h3>ハイスコア</h3>
      <div class="high-score" id="high-score">0</div>
   </div>
   ```

   これにより、次の3種類の変更を確認できます。

   - `スコア`ラベルを`現在のスコア`に変更する。
   - `ハイスコア`情報を追加する。
   - `status`情報を削除する。

1. 作業ディレクトリと直前のコミットとの差分を表示します。

   ```bash
   git diff src/index.html
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/f41d6917-1651-4549-bb7b-5441a1832e38"/>

1. 変更をステージングエリアに追加します。

   ```bash
   git add src/index.html
   ```

1. 同じ比較をもう一度実行します。作業ディレクトリとステージングエリアが一致したため、差分は表示されません。

   ```bash
   git diff src/index.html
   ```

1. ステージングエリアと直前のコミットとの差分を表示します。

   ```bash
   git diff --staged src/index.html
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/f6aad38c-56fa-49ed-8209-9fe249c209ff"/>

1. 次のメッセージで変更をコミットします。

   ```md
   git commit -m "Add element for showing high score"
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/8381b943-ca22-4b22-97b5-4520e174fc4c"/>

### ⌨️ アクティビティ2: VS Codeで差分を確認する

さらにゲームを変更し、VS Codeで差分を表示してみましょう。

1. `src/patterns.js`を開きます。

1. 3行目付近にある`ヌルポインター`のパターンを、次の内容に置き換えます。

   ```txt
   {
     name: "ヌルポインター",
     pattern: [
       [0, 1, 1, 1, 0],
       [0, 1, 0, 1, 0],
       [0, 1, 1, 1, 0],
       [0, 0, 1, 0, 0],
       [0, 0, 1, 0, 0],
     ],
   },
   ```

1. **エクスプローラー**で`patterns.js`の色が変わり、変更を示す`M`が付いたことを確認します。

   <img width="350px" src="https://github.com/user-attachments/assets/93a8f34c-9b16-4783-bc46-81532cdeffdf"/>

1. **ソース管理**タブを開きます。**変更**一覧の`patterns.js`をダブルクリックして、差分表示を開きます。

   <img width="350px" src="https://github.com/user-attachments/assets/4dce9e42-caca-4c6e-a6fe-8d83d58cd06d"/><br/>

   <img width="500px" src="https://github.com/user-attachments/assets/4c410689-2a53-462f-9200-79d21bddbf2c"/>

   > 💡 **ヒント**: 差分表示では内容を編集でき、変更をすぐに確認できます。

1. ファイルを**ステージング**エリアに追加します。⚠️ まだコミットしないでください！

   ファイルの内容がステージングエリアと一致したため、差分表示がなくなります。

   <img width="500px" src="https://github.com/user-attachments/assets/b1274ece-2b03-42d2-88e8-9f3aaaa8f2c5"/>

1. **ステージングされた変更**一覧の`patterns.js`をダブルクリックし、差分表示を開きます。

   今度は編集できません。コミットに備えてステージングエリアが確定しているためです。

   <img width="350px" src="https://github.com/user-attachments/assets/da306727-49f1-4f73-9f38-3a0e5d406cef"/><br/>

   <img width="500px" src="https://github.com/user-attachments/assets/de1448eb-d0dd-4ec5-89a2-74fb4aa1cf5f"/>

1. 次のメッセージで変更をコミットします。

   ```txt
   Make null pointer pattern easier to complete
   ```

1. 新しいコミットがリポジトリに追加されると、Monaが作業を確認します。少し待ってコメントを確認しましょう。進捗状況と次のステップが返信されます。

<details>
<summary>うまくいかない場合 🤷</summary><br/>

- 変更一覧が1画面に収まらない場合は、`q`キーを押すとスクロール表示を終了できます。

</details>
