### Cache

#### Micro-caching

當你有網站內容（例如公車到站資訊好了），會變動非常頻繁，但大家看到的內容卻是一樣時，可以考慮採用 Micro-caching
概念上是這樣， Micro-caching 與一般的 content caching 沒有差別，唯一不同的地方只是 cache 時間縮到非常短（例如一秒），來擋住短時間內的相同 Requests。

* [The Benefits of Microcaching with NGINX](https://www.nginx.com/blog/benefits-of-microcaching-nginx/)
* [https://blog.stackpath.com/glossary/micro-caching/](https://blog.stackpath.com/glossary/micro-caching/)