# 概要

インストールされているnode.jsのバージョンによって動く/動かないソフトウェアがあるので、複数のnodeを管理できるような環境をwindows上で構築する。

## 対象

Windows Powershellが動作する事。

## 目的

nvsを導入し、複数のnode環境をバージョン管理できるようにする。

# 手順

### nvsをインストール

https://github.com/jasongin/nvs/releases

上記リンクから最新版のnvs-\*.\*.\*.msiをダウンロードし実行。

インストール作業は基本的に全てnextで良い。

### nodeのインストール

windowsキー+Rキーで「ファイル名を指定して実行」ウィンドウを出し、**powershell**と入力してEnterを押し、powershellを立ち上げる。

powershellで**nvs**と入力してEnterを押す。

※コマンドが見つからない場合はPCの再起動を試す。

### 使用するnodeの設定

nvsコマンドを実行すると、使用するnodeのバージョンを選ぶ画面が出る(select a version~等)。

ここで矢印キーの上下で**Download another version**を選択し、Enterを押す。

インストール可能なバージョンの一覧が出るので、上下キーで選択し、Enterを押すと、選択したバージョンのnodeがインストールされる。

### 動作確認

powershellで**node -v**と入力し、先程インストールしたバージョンが表示されれば導入は成功。

また、nvmコマンドで表示されるインストール済のバージョン一覧を選択すると、使用するバージョンを切り替えられる。

選択後、node -vコマンドでバージョンが切り替わっていれば成功。



# .node-versionによる自動管理

### フォルダ毎に使用するバージョンを自動で管理する

あるプロジェクトのフォルダに「.node-version」というファイルがある場合、その内容に基づいて自動で使用するバージョンに変更/インストールしてくれる。この機能は下記手順で有効化できる。

1. powershellで**Start-Process powershell.exe -Verb runas**と入力し、Enterを押して実行する
2. 管理者権限を要求するメッセージが表示されるので、「はい」を押す(必要であれば、管理者に問い合わせる)
3. 管理者モードのpowershellが表示されるので、**nvs auto on**と入力し、Enterを押して実行する

以上で自動切り替えが有効になる。.node-versionファイルのあるフォルダをpowershellから開くと、自動でバージョンが切り替えられ、メッセージが表示される(例:*PATH += $env:LOCALAPPDATA\nvs\node\14.9.0\x64*)。

***

その他の仕様等に関しては本家サイトを参照。
https://github.com/jasongin/nvs