# はじめに

とりあえず、セキュリティの機能はちょこちょこと知ってるけど、  
どんなのがあって、どんな時に使ってとかの全体的な把握ができてない

細かいところも、ケーススタディとゆーか、実際にはこんなのに使うのとかもフワっとしてる

## 目的

* その辺りを明確化すっぞ  
* あとはそれらを用いて何するか
	* 権限設定とか
	* セキュリティどの程度まではやるかとか


# 機能

とりま機能のリストアップ


* UserAccount
* ServiceAccount
* RBAC
* SecurityContext
* PodSecurityContext
* PodSecurityPolicy
* NetworkPolicy

カテゴライズ的には以下が大枠かな

* アカウント管理、認証認可的なの
* セキュリティ的なの（これはさらに2種って感じ）
	* podやコンテナ
	* ネットワーク

## アカウント管理、認証認可的なの

すげーざっくりいうと、アカウント作って、ロールを作ってアカウントと紐づけて権限管理する

* UserAccount
* ServiceAccount
* RBAC

アカウント系が認証で、Role系が認可かな

それらを含めて、AdmissionControlとかゆー機能として使うのかな

プラグインみたいに、他機能にガッチャンコして使うのかな

とりあえず認証認可とこの辺りのリソースと、AdmissionControlの関係性がよく分からん

## セキュリティ的なの

これもざっくり、コンテナやPodの実行権限的なのとネットワーク回りを管理する

* SecurityContext
* PodSecurityContext
* PodSecurityPolicy
* NetworkPolicy

実行ユーザーだったり、カーネルの値への権限だったりとかを定義できる

NetworkPolicyは、Pod同士の通信ルールを規定できる。  
基本Podは全て相互通信可能なので、逆にこれを利用してホワイトリスト方式にしたりもできる















