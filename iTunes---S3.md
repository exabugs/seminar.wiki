
s3をマウントできる goofys を Mac で試す
http://rochefort.hatenablog.com/entry/2016/02/02/080000

https://github.com/s3fs-fuse/s3fs-fuse

go のインストール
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
export AWS_ACCESS_KEY_ID='AKIAXXXXXXXXXXXXWGOA'
export AWS_SECRET_ACCESS_KEY='oBn9XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXMv/t'
export AWS_REGION='ap-northeast-1'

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
