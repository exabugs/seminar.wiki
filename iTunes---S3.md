
s3をマウントできる goofys を Mac で試す
http://rochefort.hatenablog.com/entry/2016/02/02/080000

https://github.com/s3fs-fuse/s3fs-fuse

### OSXFUSE のインストール
http://osxfuse.github.io/

### go のインストール
```
$ brew install go
```
```
$ brew install go
==> Downloading https://homebrew.bintray.com/bottles/go-1.5.1.yosemite.bottle.ta
######################################################################## 100.0%
==> Pouring go-1.5.1.yosemite.bottle.tar.gz
==> Caveats
As of go 1.2, a valid GOPATH is required to use the `go get` command:
  https://golang.org/doc/code.html#GOPATH

You may wish to add the GOROOT-based install location to your PATH:
  export PATH=$PATH:/usr/local/opt/go/libexec/bin
==> Summary
🍺  /usr/local/Cellar/go/1.5.1: 5330 files, 273M
```
```
$ vi ~/.bashrc 
```

```
export PATH=$PATH:/usr/local/opt/go/libexec/bin
export GOPATH=$HOME/go/third-party:$HOME/go/my-project
export PATH=$HOME/go/third-party/bin:$HOME/go/my-project/bin:$PATH
```

新しく ターミナルを立ち上げて、go と入力して動作すればOK。




goofys のインストール
```
$ go get github.com/kahing/goofys
$ go install github.com/kahing/goofys
```


-f をつけるとログ掃きながらforegroundで実行してくれます。

```
#!/bin/bash

#goofys -f --profile itunes --region ap-northeast-1 exabugs.itunes itunes
goofys --profile itunes --region ap-northeast-1 exabugs.itunes itunes
```


### AWS 設定

```
$ vi ~/.aws/credentials 
```

```
[itunes]
aws_access_key_id=AKIAXXXXXXXXXXXXV3OA
aws_secret_access_key=OMqdXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXIdtgN
```


Mac OS X Yosemiteでyas3fsを使ってS3をマウントする
http://qiita.com/mmizutani/items/69687c88386e7eb12bb7

1. http://osxfuse.github.com/ からosxfuse.dmgをダウンロードしてきてインストール。
1. pythonをインストール。
1. pip install yas3fs
1. S3のバケットとアクセス権限者を作成。
1. S3のアクセスIDとキーを.bash_profileに追記。

    ```
export AWS_ACCESS_KEY_ID=YOUR_S3_ACCESS_ID
export AWS_SECRET_ACCESS_KEY=YOUR_S3_ACCESS_SECRET_KEY
```
1. ターミナルで

    ```
$ mkdir ~/s3
$ yas3fs s3://your-s3-bucket-url ~/s3
```
これでFinderでもS3バケット内のファイルの読み書き操作ができる。 アンマウントは$ umount ~/s3。

バケット名に「.」が含まれているとNG
(S3がワイルドカード SSL 証明書を使っているため)