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

カテゴライズ的には以下の3種が大枠かな

* アカウント管理的なの
* セキュリティ的なの
	* podやコンテナ
	* ネットワーク
* 認証認可的なの

## アカウント管理的な

すげーざっくりいうと、アカウント作って、ロールを作ってアカウントと紐づけて権限管理する

* UserAccount
* ServiceAccount
* RBAC



## セキュリティ的なの

これもざっくり、コンテナやPodの実行権限的なのを管理する

* SecurityContext
* PodSecurityContext
* PodSecurityPolicy
* NetworkPolicy

実行ユーザーだったり、カーネルの値への権限だったりとかを定義できる

NetworkPolicyは、Pod同士の通信ルールを規定できる。  
基本Podは全て相互通信可能なので、逆にこれを利用してホワイトリスト方式にしたりもできる


## 認証認可












