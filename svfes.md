# サバフェス


http://www.dm-net.co.jp/calendar/2015/023394.php

心臓が血液を送り出す速さは運動の強さによって変化します。人にはそれぞれ適切な運動強度があり、それを知る目安になるのが脈拍数です。もっとも脂肪燃焼の効率がよい心拍数（目標心拍数）は「カルボーネン法」で割り出せます。計算式は以下の通りです。
```
目標心拍数＝運動強度×（最大心拍数－安静時心拍数）＋安静時心拍数
最大心拍数＝220－自分の年齢
(心拍数と脈拍数はほぼ同じです)
```
歩くことで上昇した心拍数が目標心拍数に近く、なおかつ越えない程度であれば、自分にあったペースでウォーキングができていることになります。
脈拍数は、手首に指を当てて、1分間の脈拍を数えれば分かりますが、最近では、手首に巻くだけで手軽に脈拍数を持続して測れる便利な脈拍計も開発されています。

## Nginx

```
-rw-r--r-- 1 root root    899183  2月 25 00:01 nginx-1.9.12.tar.gz
```

```
$ yum install openssl-devel gcc
```

```
$ sudo groupadd -g 500 nginx
$ sudo useradd -g nginx -u 500 -s /sbin/nologin -d /var/www nginx
```

```
$ ./configure --prefix=/opt/nginx --user=nginx --group=nginx --with-http_ssl_module
$ make
$ sudo make install
```

## Elasticsearch

```
-rw-r--r-- 1 root root  32724112  3月 10 05:44 kibana-4.4.2-linux-x64.tar.gz
-rw-r--r-- 1 root root  29424648  3月 15 21:05 elasticsearch-2.2.1.tar.gz
-rw-r--r-- 1 root root 160172211  3月 18 14:32 jdk-8u72-linux-x64.rpm
```

nginxでkibanaを配信する / nginxをelasticsearchのリバースプロキシとするAdd Star
http://www.xmisao.com/2014/05/09/nginx-kibana-elasticsearch.html

nginxでBasic認証をする
http://qiita.com/hayak/items/97c99dfbc82daed0ad45

## 起動

 - nginx
自動起動がうまくいかないので、ps aux でプロセスを削除
```
/etc/init.d/nginx start
```

 - elasticsearch
root で起動しちゃう
```
$ ./elasticsearch -Des.insecure.allow.root=true
```

## テスト
 - elasticsearch : http://210.129.18.69/es/
 - kibana        : http://210.129.18.69/
