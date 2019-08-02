1.
幫樹梅派弄SSH
SSH介紹
http://www.ruanyifeng.com/blog/2011/12/ssh_remote_login.html
用Putty連
https://sites.google.com/site/raspberrypidiy/pc-to-rpi/ssh

但問題來了，putty是用ip連，ifconfig只是同一個區網的ip，不是真正的ip啊，
解法:
讓電腦跟樹梅派都在同一個手機連就好了.....

.........

要念的東西 > 怎麼讓樹梅派有固定ip，不用同區網也可以連

.........

2.
幫樹梅派架ftp
http://yhhuang1966.blogspot.com/2017/02/ftp.html
就可以跟樹梅派傳檔案了~

3.
開始處裡紅外線訊號
造這個可以設定好環境

http://yoshiesk.blogspot.com/2017/09/lirc.html

但遇到問題是抓不到冷氣的紅外線訊號，(抓不到gap)
像電視遙控器那種，只要按著不放，遙控器就會一直發訊號，
每個訊號中間都會有一個gap間隔，來切開訊號，
但像冷氣遙控器這個，你按一下不管按再久他就是只會發一次訊號的，就沒有gap，
就不能用那個網頁的方法來抓

p.s.
紅外線格式

http://www.voidcn.com/article/p-umsecbtc-by.html

https://blog.51cto.com/wb127/498822

紅外線原理

http://coopermaa2nd.blogspot.com/2010/01/nec-ir-protocol.html

.........

要念的東西 > modprobe 這個指令幹嘛用的

.........

4.
要抓冷氣遙控器訊號，目前是看這篇
https://www.cnx-software.com/2017/03/12/how-to-control-your-air-conditioner-with-raspberry-pi-board-and-anavi-infrared-phat/