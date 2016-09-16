## FAQ
    Q. エラー: Could not resolve host: github.com
A. プロキシを正しく設定していないと表示される。<br>
以下の2つの設定がされているか確認してください。

    $ git config --list
    http.proxy=proxy.kanto.sony.co.jp:10080
    https.proxy=proxy.kanto.sony.co.jp:10080
設定されていない場合は、設定してください（設定箇所はツールによって異なります）。

    Q.  エラー: fatal: Authentication failed
A. 二因子認証を設定している場合、パスワードは Access Tokenを入力する必要があります。

    Username for 'https://github.com': << ユーザ名を入力 >>
    Password for 'https://***@github.com': << Access Tokenを入力 >>

Access Tokenは、<br>
GitHub - Settings - Personal access tokens 「Generate new token」で生成できます。<br>
生成する際の設定はとりあえず、デフォルトで良い様です。<br>
descriptionには適当な名前を付けてください。

    Q.  SSH接続は使えない？
A. FireWallの関係で使えない様です。
