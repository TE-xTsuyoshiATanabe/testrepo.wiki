## ソース整形時に実行するコマンド
astyle --style=1tbs -p -H -U < before.c > after.c

**副作用や改善案が見つかったら JIRAの AIZUDV-610に記載お願いします。**

### オプションの意味
--style : {} とif - elseのブロックのスタイル。4 spaceインデント<br>
-p : オペレータ前後にスペース挿入<br>
-H : if,forなどの (の前にスペース挿入<br>
-U : ()前後の不要なスペースを除去

### Link(downloadとマニュアル)
http://astyle.sourceforge.net/<br>
http://astyle.sourceforge.net/astyle.html<br>
マニュアルは、インストールされたフォルダのdoc内にもあります。

### 判明しているうまくいかない点
    (1) func(a, b ,  c, d)とあるときにカンマ前後のスペースが残る(例で言うと、bの後と、cの前の余分なスペースが残る）
    (2) ポインタのキャスト(char) *p; が、(char) * p;の様に*の前後にスペースが入る。
    (3) ifブロックのコメントが、elseの直前に存在すると、 } else { が同一行に修正されない。
        if ( ) {
          ...
        } // コメント
        else {
           ...
        }
        => 自動的に以下の様には修正されない。
        if ( ) {
            ...
        } else { // コメント
            ...
        }