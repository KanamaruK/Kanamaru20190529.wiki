# kind

いったん殴りガキ

https://blog.cybozu.io/entry/2019/07/03/170000

入れるためにまずGOインスコ

https://qiita.com/yoskeoka/items/0dcc62a07bf5eb48dc4b
https://qiita.com/spiegel-im-spiegel/items/dca0df389df1470bdbfa


■エラー

build sigs.k8s.io/kind: cannot load golang.org/x/text/secure/bidirule: rename C:\Users\SLC-USER\go\pkg\mod\golang.org\x\text@v0.3.0.tmp-494096577 C:\Users\SLC-USER\go\pkg\mod\golang.org\x\text@v0.3.0: Access is denied.


調べたけど、そんなファイル隠しファイルでも存在しない

もっかいkindインストール実行したら、それだけつくられた

go: extracting golang.org/x/text v0.3.0


んでインストールできた


$ kind version
v0.4.0




-----------------------

とりま作ったやつ使うときは、

■一番シンプルなやつ
export KUBECONFIG="$(kind get kubeconfig-path --name="kind-cluster-maru")"


■マルチノード
export KUBECONFIG="$(kind get kubeconfig-path --name="multi")"


てかこれマスターノードは入れるし便利だな
