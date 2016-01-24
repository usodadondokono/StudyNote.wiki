## Compile and Install

2016/1/23時点Mac OS X
miniunpncがhomebrew(昔は古いバージョンをダウンロードすることもできたらしいがもう無理らしい)
では最新版しかインストールできない

miniunpncが最新版だとunpnDiscoverの引数が従来と変わっているらしくコンパイルエラーが発生
miniunpncの古いバージョンをダウンロード(miniupnpc-1.9.tar.gz)し、手元でコンパイル＆インストール
途中の1.9と最新版の間のものも試したがコンパイルできず。

~~~
su
INSTALLPREFIX=/usr/local make install
exit
~~~

usr/localを指定しないとrootlessとかの問題？でusr以下へルートですらmkdirできないらしく
permissionエラーが出る。

macの場合、ルートの設定を事前にしておくこと

そののちにbitcoindをmake installするとwarningが複数出るものの深刻なものはなくコンパイルできたっぽい

## regtest mode の起動

インターネッツに接続しなくても使えそうなregtestmodeを使う

ここも[参照](https://bitcoin.org/en/developer-examples)

まずconfファイルを作る必要あり