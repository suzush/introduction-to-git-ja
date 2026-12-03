## ステップ5: ブランチを使う

ゲームがGitで管理されるようになり、動作するバージョンに戻せることが分かりました。また、コミットする変更を正確に確認できるため、関係のない変更が履歴に含まれる心配もありません。

ただし、ここでいくつか疑問が浮かびます！😱

「履歴が複雑になるのをどう防げばいい？」

「未完成の作業で動かないバージョンが履歴に入るのをどう避ければいい？」

「複数の機能や修正を同時に進めるには？」

### 📖 理論: ブランチを理解する

Gitのブランチは、特定のコミットを指す軽量なポインター（ラベルのようなもの）です。元のバージョンに影響を与えずに分岐した状態で作業できます。機能を並行して開発したり、共同作業したりするのに便利です。

主な用語:

- **`main`ブランチ**: 通常、信頼できる動作バージョンとして使われる最初のブランチです（以前は`master`と呼ばれていました）。
- **フィーチャーブランチ**: 信頼できるバージョンに影響を与えず、安全に開発するための分離された作業場所です。
- **マージ**: 異なるブランチの変更を統合することです。

### ブランチを統合する方法

コミットを整理する方法はいくつかあります。整理のスタイル、透明性、追跡しやすさに応じて使い分けます。よく使われる方法を紹介します。

**Fast-forwardマージ**: 子ブランチの新しいコミットを親ブランチに進めます。

<div align="center">

**前: 元の状態**

```mermaid
gitGraph LR:
   commit id: "A"
   commit id: "B"
   branch feature
   commit id: "C"
   commit id: "D"
```

**後: Fast-forwardマージ**

```mermaid
gitGraph LR:
   commit id: "A"
   commit id: "B"
   commit id: "C"
   commit id: "D"
```

</div>

**マージコミット**: 子ブランチの変更を親ブランチに1つの新しいコミットとして適用します。追跡できるように、子ブランチの履歴を残します。

<div align="center">

**前: 元の状態**

```mermaid
gitGraph LR:
   commit id: "A"
   commit id: "B"
   branch feature
   commit id: "C"
   commit id: "D"
   checkout main
```

**後: マージコミット**

```mermaid
gitGraph LR:
   commit id: "A"
   commit id: "B"
   branch feature
   commit id: "C"
   commit id: "D"
   checkout main
   merge feature id: "E"
```

</div>

**Squashマージ**: 一方のブランチにある複数のコミットを、もう一方のブランチに1つの新しいコミットとしてまとめます。

<div align="center">

**前: 元の状態**

```mermaid
gitGraph LR:
   commit id: "A"
   commit id: "B"
   branch feature
   commit id: "C"
   commit id: "D"
```

**後: Squashマージ**

```mermaid
gitGraph LR:
   commit id: "A"
   commit id: "B"
   commit id: "C+D"
```

</div>

### よく使うGitコマンドは？

- `git branch my-new-feature`: 現在のブランチから新しいブランチを作成します。
- `git checkout my-new-feature`: 履歴内の別バージョンに作業ディレクトリを切り替えます。
- `git merge`: あるブランチのコミットを別のブランチに適用します（既定ではFast-forwardマージ）。

<!-- > [!TIP]
> `git reset --soft HEAD~1`を使うと、直前のコミットを簡単に取り消せます。VS Codeでは、コマンドパレットで`Undo Last Commit`を検索してください。 -->

> [!TIP]
> Git 2.23では、ブランチ管理を簡単にする`git switch`コマンドが導入されました。今後、このコマンドを目にする機会が増えるでしょう。

<!-- Since Git 2.23 -->
<!-- `git switch --create <branch name>` -->
<!-- `git switch branch-name` -->

### ⌨️ アクティビティ1: CLIでブランチにコミットする

ブランチを作成し、そこに変更をコミットしてみましょう。

1. まず履歴を確認します。まだブランチがなく、履歴が一直線になっていることを確認してください。

   ```bash
   git log --all --graph --oneline
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/2055347b-28a5-40cd-9fcc-b57b2b44b857"/>

1. 新しいブランチを作成して切り替えます。

   ```bash
   git branch fix-incomplete-high-score
   git checkout fix-incomplete-high-score
   ```

1. 利用可能なブランチの一覧を表示します。

   ```bash
   git branch --list
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/6eb8ba89-73b1-4398-b567-3833fa086d80"/>

1. ハイスコア機能を修正するために`index.js`を開きます。

1. 41行目にハイスコア用の変数を追加し、コミットします。

   ```js
   let highScore = 0;
   ```

   ```bash
   git add src/index.js
   git commit -m "Add new variable for tracking high score"
   ```

1. 61行目にローカルストレージからスコアを読み込むコードを追加し、コミットします。

   ```js
   // Load high score from localStorage
   highScore = parseInt(localStorage.getItem("stackOverflownHighScore")) || 0;
   document.getElementById("high-score").textContent = highScore;
   ```

   ```bash
   git add src/index.js
   git commit -m "Add loading of stored high score"
   ```

1. 313行目の`updateScore`関数を置き換えて、ハイスコアを記録するようにし、コミットします。

   ```js
   function updateScore() {
     document.getElementById("score").textContent = score;

     // Update high score if current score exceeds it
     if (score > highScore) {
       highScore = score;
       document.getElementById("high-score").textContent = highScore;
       localStorage.setItem("stackOverflownHighScore", highScore);
     }
   }
   ```

   ```bash
   git add src/index.js
   git commit -m "Add logic to keep track of highest score"
   ```

1. もう一度履歴のグラフを確認します。フィーチャーブランチに`main`より3つ多くコミットがあり、現在の位置を示す`HEAD`が付いています。

   ```bash
   git log --all --graph --oneline
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/cf86fbf8-1efd-4ad8-a916-da129c1b4b4c"/>

1. `main`ブランチに戻ります。

   ```bash
   git checkout main
   ```

1. 新しい機能をマージします。

   > 🪧 **注**: 学習のため、ブランチの履歴が見えるように「Fast-forwardしない」方法を使います。履歴の図がより分かりやすくなります。

   ```bash
   git merge --no-ff fix-incomplete-high-score -m "Fix high score tracker"
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/6ee45d40-e25c-4c03-907c-063d57273a7e"/>

1. 履歴のグラフをもう一度確認します。並行していたブランチがマージされたことが分かります。

   ```bash
   git log --all --graph --oneline
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/44ac3dd2-9d2d-4551-9cb5-c03f05fabdd1"/>

1. マージ済みで不要になったフィーチャーブランチのポインター（ラベル）を削除します。

   ```bash
   git branch --delete fix-incomplete-high-score
   ```

   > 🪧 **注**: ブランチの内容ではなく、ブランチを参照するための名前が削除されます。

### ⌨️ アクティビティ2: VS Codeでブランチにコミットする

1. 左側のナビゲーションで**ソース管理**タブを開きます。ステップ3で表示した**グラフ**パネルが見えることを確認し、変更に応じた更新を見てみましょう。

1. 左下のステータスバーにあるブランチ名`main`をクリックします。選択肢が表示されます。

   <img width="350px" src="https://github.com/user-attachments/assets/ca6c38bc-631e-48f4-980b-434a9b0f0fc1"/><br/>

1. **新しいブランチの作成...**を選び、次の名前を入力します。

   <img width="350px" src="https://github.com/user-attachments/assets/d3f26f30-3f8f-4cbb-8fb2-5754838b0fdf"/>

   ```txt
   add-level-counter
   ```

   <img width="350px" src="https://github.com/user-attachments/assets/e3ce472c-650c-4674-a778-ad2e310ef0c6"/>

1. `index.html`を開きます。21行目に現在のレベルを表示する要素を追加し、変更をコミットします。

   ```diff
   <h3>レベル</h3>
   <div class="score" id="level">1</div>
   ```

   コミットメッセージ:

   ```txt
   Add element to display current level
   ```

1. レベルカウンターを追加するために`index.js`を開きます。

1. 42行目にレベルを記録する変数を2つ追加し、変更をコミットします。

   ```js
   let level = 1;
   let patternsCleared = 0;
   ```

   コミットメッセージ:

   ```txt
   Add variables for level and clear counter
   ```

1. 273行目の`checkPatternMatch`関数を次の内容に置き換え、変更をコミットします。

   ```js
   function checkPatternMatch() {
     for (let startRow = 0; startRow <= ROWS - PATTERN_SIZE; startRow++) {
       for (let startCol = 0; startCol <= COLS - PATTERN_SIZE; startCol++) {
         if (matchesPattern(startRow, startCol)) {
           clearPattern(startRow, startCol);
           score += 100;
           patternsCleared++;
           if (patternsCleared % 5 === 0) {
             level++;
             dropInterval = Math.max(200, 1000 - (level - 1) * 100);
             document.getElementById("level").textContent = level;
           }
           updateScore();
           setNewTargetPattern();
           return;
         }
       }
     }
   }
   ```

   コミットメッセージ:

   ```txt
   Add logic to calculate level
   ```

1. **グラフ**パネルで、追加したコミット、以前のブランチ、最初のコミットを含む履歴全体を確認します。

   <img width="350px" src="https://github.com/user-attachments/assets/66b8c419-3935-46e8-9905-b6ed4f5de75c"/>

1. マージの準備として、もう一度ブランチ名をクリックし、`main`ブランチを選択します。

   <img width="350px" src="https://github.com/user-attachments/assets/133f6dfa-c2fc-44e0-a945-4a62101abcf6"/><br/>

   <img width="350px" src="https://github.com/user-attachments/assets/1c2e4ce9-3c10-4fb0-9eba-e789bd1de525"/>

1. 三点メニュー（`...`）をクリックし、**ブランチ**から**マージ...**を選びます。通常の**Fast-forward**形式でマージされたことを確認します。

   <img width="350px" src="https://github.com/user-attachments/assets/7b21ad36-5012-4fb2-a30a-c02a5884ea52"/><br/>

   <img width="350px" src="https://github.com/user-attachments/assets/aa35bdc4-9a90-4c62-a43c-9de9838d15a6"/><br/>

   <img width="350px" src="https://github.com/user-attachments/assets/7492e9f2-ceb4-4c10-a5da-8a20d0b59441"/>

1. 三点メニュー（`...`）をクリックし、**ブランチ**から**ブランチの削除...**を選びます。

   <img width="350px" src="https://github.com/user-attachments/assets/7b21ad36-5012-4fb2-a30a-c02a5884ea52"/><br/>

   <img width="350px" src="https://github.com/user-attachments/assets/b75f4349-c3da-4228-95c9-9025c33f01c2"/>

1. 2つのブランチがマージされると、Monaが作業を確認します。少し待ってコメントを確認しましょう。進捗状況と次のステップが返信されます。

<details>
<summary>うまくいかない場合 🤷</summary><br/>

- ブランチ名を間違えた場合は、`git branch --move old-name new-name`で名前を変更できます。

</details>
