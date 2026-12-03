## ステップ1: Gitによるバージョン管理の紹介

プロジェクトに取り組むうちに、バックアップの整理が難しくなってきました。さらに、更新内容の共有方法が人によって異なるため、共同作業も混乱しがちです。

少し調べて、[Git](https://git-scm.com/)を知りました。Gitを使うと、変更の記録や他の人との共同作業が簡単になるようです。ファイル名の付け方、共有ドライブ、メールでファイルをやりとりするといった従来の方法で起きる混乱も解消できます。

> [!IMPORTANT]
> この演習では、Gitがすでにインストールされたマシンでの使い方を学びます。
> 自分のコンピューターにインストールする場合は、コンピューターの構成によって手順が異なるため、公式の[Gitサイト](https://git-scm.com)にあるインストールガイドをおすすめします。

### 📖 理論: バージョン管理とは？

バージョン管理システムは、コードの変更を長期にわたって管理するときに開発者が直面する、次のようなよくある問題を解決します。

- バックアップと復元
- 影響を隔離した試行錯誤
- 並行開発
- ファイルのロック
- ファイルの重複
- 変更の衝突
- チームでの共同作業

次のような経験があるなら、Gitによるバージョン管理が役立つでしょう！😎

- `my-project-final-v2-really3.zip`
- 「いつ動かなくなったんだろう？何も変えていないのに！」（でも、変えたことは覚えている）
- 「ファイルがロックされている。月曜日に戻ってくるまでコピーで作業しよう。」
- 「v2が添付されていたメールはどれだっけ？先週の水曜日のメールかな。」

### 「Git」によるバージョン管理とは？

Gitは[分散型バージョン管理システム](https://en.wikipedia.org/wiki/Distributed_version_control)です。つまり、各開発者がプロジェクトの履歴をすべて含む完全なコピーを持ちます。共有場所にコピーが1つだけある集中型システムとは異なります。

これにより、次のような利点があります。

- オフラインでの作業: ほとんどの操作はローカルで処理されます。
- 高い堅牢性: 分散したコピーがバックアップの役割を果たします。
- 柔軟なワークフロー: 開発者は自分に合った手順やツールを使えます。

### Gitはどう使うの？

Gitは開発者が開発者のために作った[オープンソース](https://en.wikipedia.org/wiki/Open_source)のツールです。コミュニティによって、さまざまなニーズに応える機能が継続的に追加されています。

たとえば、Gitはほぼすべての開発ワークフローで使いやすくなっています。一般的な使い方をいくつか紹介します。

- **コマンドラインインターフェース（CLI）**: Gitの基本となるツールで、すべての機能を利用できます。
- **コードエディター**: 普段使っているコードエディターや開発ツールと連携できます。例:
  - Visual Studio Code
  - JetBrains IDE
  - Xcode
  - Emacs/VIM
- **ホスティングサービス**: Gitリポジトリをオンラインで管理し、ブラウザーから編集できます。例:
  - GitHub
  - GitLab
  - Gitea
  - Azure DevOps
  - AWS CodeCommit
  - BitBucket
- **デスクトップアプリケーション**: 使いやすいグラフィカルインターフェースを提供します。例:
  - GitHub Desktop
  - Sourcetree
  - TortoiseGit
  - GitKraken
  - Git Butler
  - その他多数: https://git-scm.com/tools/guis

### ⌨️ アクティビティ: サンプルプロジェクトを開く

Gitの練習を始めるために、まずは設定済みの開発環境を開き、サンプルプロジェクトを確認しましょう。

1. 下のボタンを右クリックして、新しいタブで**Codespaceの作成**ページを開きます。既定の設定を使ってください。

   [![GitHub Codespacesで開く](https://github.com/codespaces/badge.svg)](https://codespaces.new/{{full_repo_name}}?quickstart=1)

   > 🪧 **注**: 通常、[GitHub Codespace](https://github.com/features/codespaces)にはリポジトリのコードと必要な設定が自動的に含まれます。この演習では、一から練習できるように設定を変更しています。

1. **Repository（リポジトリ）**欄が演習のコピー先になっていて、元のリポジトリではないことを確認し、緑色の**Create Codespace（Codespaceを作成）**ボタンをクリックします。

   - ✅ 自分のコピー: `/{{full_repo_name}}`
   - ❌ 元のリポジトリ: `/skills/introduction-to-git`

1. ブラウザーでVisual Studio Codeが読み込まれるまで少し待ちます。

1. 左側のナビゲーションで**エクスプローラー**を選び、ファイルを表示します。`src/index.html`を右クリックして**プレビューの表示**を選ぶと、サンプルゲームを確認できます。

   > ❗️ **警告**: まだ何も変更しないでください！
   > まだバージョン管理を始めていません！😱

   <img width="350px" src="https://github.com/user-attachments/assets/c5f60f24-27fb-4670-ab0a-c00aa723672c"/><br/>

   <img width="500px" src="https://github.com/user-attachments/assets/a20529f3-8e42-464b-8d84-b0880dd14383"/>

> [!TIP]
> ゲームは開いたままにしておいて、変更を加えながら何度でも試してみてください！🧑‍🚀

### ⌨️ アクティビティ2: CLIでGitを使う

まずはコマンドラインインターフェース（CLI）でGitを使ってみましょう。CLIはGitのすべての機能を利用できる、最も強力な方法です。

1. 統合ターミナルが表示されていない場合は、`Ctrl+Shift+P`を押し、コマンドパレットで`View: Toggle Terminal（ターミナルの表示切り替え）`を検索して選択します。

   <img width="500px" src="https://github.com/user-attachments/assets/4bbf918a-f87c-4875-b7fd-61d8b16a70e1"/>

1. Gitがインストールされていることを確認するため、現在のバージョンを表示します。

   ```bash
   git --version
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/0e09991b-829f-4028-b951-87bc5fa47bfc"/>

1. Gitのヘルプドキュメントを表示します。

   ```bash
   git --help
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/c447adf3-9cc1-4106-9a49-f2bf705d396c"/>

### ⌨️ アクティビティ3: Gitのユーザー情報を設定する

ゲームをバージョン管理する前に、変更の作成者として記録されるよう、Gitにユーザー情報を設定しましょう。

> [!WARNING]
> Gitは作成者名とメールアドレスを履歴に保存します。リポジトリにアクセスできる人なら誰でも確認できます。GitHubでは、アカウントの[メール設定](https://github.com/settings/emails)から有効にできる、任意の[noreplyメールアドレス](https://docs.github.com/en/account-and-profile/reference/email-addresses-reference#your-noreply-email-address)が用意されています。

1. 表示名を設定します。

   ⚠️ `First`と`Last`は自分の名前に置き換えてください！

   ```bash
   git config --global user.name "First Last"
   ```

1. メールアドレスを設定します。個人のメールアドレスを公開したくない場合は、アカウントの[メール設定](https://github.com/settings/emails)でnoreplyアドレスを有効にすることも検討してください。

   ⚠️ `me@example.com`は自分のメールアドレスに置き換えてください！

   ```bash
   git config --global user.email "me@example.com"
   ```

1. 設定を表示して、変更内容を確認します。

   ```bash
   git config --global --list
   ```

   <img width="500px" src="https://github.com/user-attachments/assets/62688039-3601-4a23-8f61-408210faff0a"/>

1. 作成者情報の設定ができたら、Monaが作業を確認しているはずです。少し待ってコメントを確認しましょう。進捗状況と次のステップが返信されます。

> [!TIP]
> 複数のアカウントを使っている場合、プロジェクトごとにユーザー名とメールアドレスを変更することもできます。**既存の**プロジェクトリポジトリでは、`--global`の代わりに`--local`を使ってください。

<details>
<summary>うまくいかない場合 🤷</summary><br/>

- `"First Last"`と`"me@example.com"`を自分の情報に置き換えたことを確認してください。

</details>
