# はじめに（初回だけ）─ Claude に読ませるセットアップ手順

**使い方：** 届いた ZIP をデスクトップなどに展開し、Claude Code にこのファイルを渡して
「この手順どおりに伴走してセットアップして」と頼む。
Windows の PC を前提にしている（Mac なら田中に相談）。

ZIP の中身は今日時点のサイトの控え。実際に直すのは、手順4で GitHub から取ってくる `C:\dev\asuhare-website`（ZIP のフォルダでは直さない）。

---

## Claude へ

あすはれ薬局のホームページ（https://tetote-links.co.jp/）を、この PC から直して公開できるようにしたい。
私（無藤）は Git・GitHub に慣れていないので、**横について伴走して**ほしい。

**伴走のしかた**
- 最初に全体の流れ（0〜6）を3行で見せる。
- 1手順ずつ進める。各手順の前に「何のためか」を1行、終わったら「済んだ」と1行。
- 確かめ・インストールなど Claude ができることは Claude がやる。私の操作が要るところ（ブラウザでのログイン・承認など）は、**押す場所を具体的に**書いて、私が「できた」と言うまで待つ。
- 各手順で「済んでいるか」を先に確かめ、済んでいれば飛ばす。
- エラーが出たら、英文をそのまま見せず日本語で原因と次の一手を言う。
- 日本語・短く。専門用語には一言説明を添える。

### 0. GitHub のアカウント（本人の作業）

- まだなら https://github.com/signup で無料のアカウントを作ってもらう（作り方を1手ずつ案内）。
- できたら**ユーザー名を田中に LINE で送る**よう伝える。田中が招待を送る（手順3で使う）。
- 招待を待つ間に手順1・2を進めてよい。

### 1. 道具を入れる

- Git：`git --version` で確認。無ければ `winget install --id Git.Git -e`
- GitHub CLI：`gh --version` で確認。無ければ `winget install --id GitHub.cli -e`
- 入れた直後は PATH を読み直す：
  `$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')`

### 2. GitHub にログインする

- `gh auth status` で確認。未ログインなら、**本人に**ターミナルで `gh auth login` を打ってもらう
  （GitHub.com → HTTPS → ブラウザでログイン）。パスワードは Claude が入力しない。
- `gh auth setup-git` を実行（push のときにログインを聞かれないようにする）。
- Git の名前とメールが空なら設定してもらう：
  `git config --global user.name "<名前>"` / `git config --global user.email "<GitHubのメール>"`

### 3. 招待を受ける

- 田中から GitHub でリポジトリ `ph2144tt0609-cmyk/asuhare-website` への招待が届いている。
- `gh api user/repository_invitations` で確認し、あれば本人に了承を取ってから承認：
  `gh api -X PATCH user/repository_invitations/<id>`
- 招待のメール（GitHub から）の［View invitation］→［Accept invitation］でもよい。
- 招待が無ければ止めて「田中に GitHub のユーザー名を伝えて招待してもらって」と言う。

### 4. 手元に取り込む

- 置き場は `C:\dev\asuhare-website`（**Google Drive・OneDrive の中には置かない**。同期とぶつかって壊れる）。
  ```
  mkdir C:\dev -Force
  gh repo clone ph2144tt0609-cmyk/asuhare-website C:\dev\asuhare-website
  ```

### 5. 確かめる

- `C:\dev\asuhare-website\index.html` を Chrome で開いて表示されるか。
- `cd C:\dev\asuhare-website; git push --dry-run origin main` がエラーにならないか（書き込み権限の確認）。

### 6. 本人に伝えること（最後に）

- 次からは Claude Code で **`C:\dev\asuhare-website` フォルダを開いて**日本語で頼めばよい（ルールは同フォルダの `CLAUDE.md` に書いてあり、自動で読まれる）。
- 公開は **`公開.bat` をダブルクリック → 一覧を見て `y`**。1〜2分で本番に反映。
- お知らせ欄は HTML ではなく Google スプレッドシートで更新する。

### 7. 練習（任意）

- 本人に「試しに1か所直してみますか？」と聞く。やるなら、害のない小さな直し（例：フッターの年表記の確認）で
  「頼む → Chrome で確認 → `公開.bat` → 本番で確認」を一周する。直す所が無ければ、確認だけで終えてよい。
