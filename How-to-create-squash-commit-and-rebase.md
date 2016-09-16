## Pre-Review後、Commitを一つにまとめる手順
Pre-Reviewで、何度か修正した場合、そのまま本線にMergeすると、修正した複数の履歴が残ってしまいます。<br>
ここでは、Pre-Reviewのコミットを一つのコミットにまとめ、履歴を一つだけにする手順を記載します。

### Pre-Reviewのコミットを確認する
Pre-Reviewが完了し、メンバからLGTMを貰った後で実行する手順です。<br>
渋井さん以外のメンバからLGTMが貰えたら実施して良いです。

    1. GitHubのPull RequestのPageを開き「Merge pull request」ボタンが押せる状態になっているか確認する。
       (ボタンを押すとMergeされてしまうので押さない事)
    2. 1で、ボタンがグレーアウトされており、「This branch has conflicts that must be resolved」と表示されている場合
       => 「リベースを行う」へ進む
       1で、「This branch is up-to-date with the base branch」と表示されている場合
       => 「squash commitを作成する」へ進む

### リベースを行う
コマンドラインから実行する方法を以下に記載します。<br>
Pre-Reviewを行ったブランチ名を、pre_review_xxx としています。

    1. git checkout pre_review_xxx
    2. git rebase origin/master
    3. コンフリクトが発生するはずなので、解決する
    4. ファイル修正
    5. git add .
    6. git rebase --continue
    7. 念の為、修正内容の差分を確認する
       git diff origin/pre_review_xxx pre_review_xxx
    8. 修正完了後、下記のコマンドでGitHubにpushする。
       git push -f origin pre_review_xxx
       [注意] push -f は強制pushです。ブランチ名が間違っていないか、確認してください。
    9. push -f 時に入力するPasswordは、Access Tokenです。
    10. GitHubのPRのPageを開き、「This branch is up-to-date with the base branch」と表示されている事を確認する。
       => 「squash commitを作成する」へ進む

### squash commitを作成する
コマンドラインから実行する方法を以下に記載します。<br>
Pre-Reviewを行ったブランチ名を、pre_review_xxxとしています。<br>
Squash commitを作成するブランチ名を、review_xxxとしています。

    1. git checkout -b review_xxx
    2. git merge --squash pre_review_xxx
    3. git commit
       コミットメッセージに以下の様に、レビュー時の各CommitへのLinkを残す様にしてください。
       [Squashed commit of the following]
        commit <SHA1>
        commit <SHA1>
        commit <SHA1>
    4. 念の為、修正内容の差分を確認する
       git diff origin/pre_review_xxx review_xxx
    5. pushして、PRを作成する。

### MasterへMergeする
squash commitについて渋井さんから LGTMを貰ったらMergeして良いです。<br>
Merge完了後は、以下を実施してください。<br>
- Pre-Review用PRをcloseする。
- Pre-Review用ブランチを削除する。
- Review用ブランチを削除する。

ブランチは、PRのclosed一覧から該当のPRを開き、delete branchボタン押下で削除できます。