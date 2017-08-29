### Cache

#### Micro-Caching

當你有網站內容（例如公車到站資訊好了），會變動非常頻繁，但大家看到的內容卻是一樣時，可以考慮採用 Micro-caching

概念上是這樣， Micro-caching 與一般的 content caching 沒有差別，唯一不同的地方只是 cache 時間縮到非常短（例如一秒），來擋住短時間內的相同 Requests。

也就是說，一秒之中不管有幾個 Request，最後都只會有一個 Request 打回 Server，所以 Server 最大承受的量就是一秒一個而已。

* [The Benefits of Microcaching with NGINX](https://www.nginx.com/blog/benefits-of-microcaching-nginx/)
* [https://blog.stackpath.com/glossary/micro-caching/](https://blog.stackpath.com/glossary/micro-caching/)

#### 課外讀物
* [Cache Replacement Policies - 當 Cache 存滿時的替換方法](https://en.wikipedia.org/wiki/Cache_replacement_policies)
  * LRU (Least Recently Used): 最近最少用的，先被踢掉
    * [node-lru-cache](https://github.com/isaacs/node-lru-cache)