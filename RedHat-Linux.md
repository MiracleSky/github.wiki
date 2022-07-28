# 環境構築

RedHat Linux の環境建てる際のメモ

## アカウント登録

[公式](https://access.redhat.com/) にアクセスしてアカウント情報を登録してログインする。

## ダウンロード

画面レイアウトがちょいちょい変わるが、公式よりRedHat Linuxのiso（DVDのやつ）をダウンロード

## インストール

VMWare Player で RedHat Linux を選択して、ダウンロードしたISOを指定して起動。そのままインストール。  
rootの設定なんかもあるが、デフォルト設定でインストール。

## サブスクリプション登録

OSインストール直後は普通に操作は出来るものの yum が使えない。  
サブスクリプション（個人利用は1年間使用可能＆更新可能）の登録が必要なため、以下の手順で登録する。

1. yum update でエラーが出ることを確認する
2. subscription-manager registerでユーザー名とパスワードを聞かれるので、RedHatの公式に登録したユーザー/パスワードで登録する
3. subscription-manager attach --pool 2c94ee3d823c129f01*************  
でアタッチ。プールのIDは公式にログインして、[サブスクリプション](https://access.redhat.com/management/subscriptions) のページで確認する。  
ググると subscription-manager list で出てくる…とあるが、「Red Hat Developer Subscription for Individuals」サブスクリプションを使いたいので公式から持ってくる。  
4. 登録出来たら yum update でyumをアップデートしておく。これで失敗しなければ問題ない。  

## Apache

### インストール＆起動確認

root に変更してから以下順に実行

yum -y install httpd  
systemctl start httpd  
curl http://localhost | head  

これでHTMLが返ってくれば起動している。

## 外部公開

というか、仮想環境に建てたApacheにアクセスしたいのでファイヤーウォールを止める。

1. ファイヤーウォールの状態を確認  
> systemctl status firewalld  
Active: active (running)  
実行されている。
2. 停止コマンド  
> systemctl stop firewalld
3. ファイヤーウォールの状態を確認  
> systemctl status firewalld  
Active: inactive (dead)  
停止されていることを確認。

この状態であれば http://[ip] で外部からアクセスできることが確認できる。

## Linuxの基本操作

### ip確認

ip address  
コマンドで出てくる inet ～の部分がipアドレス。