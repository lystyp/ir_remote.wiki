本來想要用windows 配docker模擬樹梅派，來跑看看相機的library，
但是發現docker的container抓不到windows的USB，好像windows也不支援USB給docker用，
所以還是只能直接在樹梅派上try了

--------------
目前是參考這個
http://blake31113.github.io/2014/07/10/[%E5%88%86%E4%BA%AB][Raspberry-Pi-%E6%A8%B9%E8%8E%93%E6%B4%BE][Ras-PI-+-Webcam-+-MJPG-streamer-%E5%8D%B3%E6%99%82%E7%9B%A3%E6%8E%A7%E5%BD%B1%E8%B1%A1]/
可以順利抓到影像了，
他影像是用 8080 port 來讓別人抓，
那我要試著用我的server去抓8080 port，在結合起來一起傳出去外網囉

好，失敗。不知怎麼傳串流還要用port轉傳，
來研究source code，看怎麼包到code裡面好了

--------------
Fuuuuuuuuuuuuuuuuuuck!
意外發現nodejs有類似重新導向url的功能，
會是client > ir server > local camera server，
重新導向的時候，不是叫client自己用url重新去連local server，
而是讓ir server當作中介，去連local camera server，再發回應到client之類的吧，
總之就是連127.0.0.1:8080的是ir server不是client
看看這篇的request library on which request-promise
https://stackoverflow.com/questions/46145738/stream-response-into-http-response

有一個問題是，導向
http://172.20.10.2:8080/stream_simple.html/?action=stream
這個不行，他是回傳整個html，然後再根據html去要串流影像

要導向這個
http://127.0.0.1:8080/?action=stream
直接回傳串流影像才行QAQ

---------
待念:
nodejs持續傳串流的原理
下面這篇有類似的關鍵字
http://smandyscom.blogspot.com/2017/10/raspberry-piflask-mjpg-stream.html
就是類似 stream response之類的