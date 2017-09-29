### Fundamental
* [HTTP - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP)

### Security
* [OWASP - Clickjacking](https://www.owasp.org/index.php/Clickjacking)
* [OWASP - Cross-Frame Scripting (XFS)](https://www.owasp.org/index.php/Cross_Frame_Scripting)

### Stylesheet
* [CSS 技術的過去與未來](https://www.w3cplus.com/css/css-evolution.html)
* [CSS Modules](https://github.com/css-modules/css-modules)
* [Styled-Components](https://www.styled-components.com/)

### Query Language
#### GraphQL
* [【GraphQL Taiwan】Meetup 001 議程錄影及投影片](https://blog.yoctol.com/graphql-taiwan-meetup-1-4a12079a63be)

### Performance

#### Profiling with Chrome DevTools

* [Get Started With Analyzing Runtime Performance](https://developers.google.com/web/tools/chrome-devtools/evaluate-performance/)
* [
Performance Analysis Reference](https://developers.google.com/web/tools/chrome-devtools/evaluate-performance/reference)

#### `<script>` tag
* `<script>`
* `<script defer>`
  * Set to indicate to a browser that the script is meant to be executed after the document has been parsed, but before firing **DOMContentLoaded**.
  * Run in `<script>` tag's order. Suit for document's scripts.
* `<script async>`
  * Indicating that the browser should, if possible, execute the script asynchronously.
  * Execute independently. Load first run first. Suit for independent script.
* `<script type="module">`
* `<script type="module" async>`
* [時序圖](https://html.spec.whatwg.org/images/asyncdefer.svg)
* [MDN - script](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)

所有 script tag 的 attribute

```
src — Address of the resource
type — Type of embedded resource
nomodule — Prevents execution in user agents that support module scripts
charset — Character encoding of the external script resource
async — Execute script when available, without blocking
defer — Defer script execution
crossorigin — How the element handles crossorigin requests
nonce — Cryptographic nonce used in Content Security Policy checks [CSP]
integrity — Integrity metadata used in Subresource Integrity checks [SRI]
```

* [Page lifecycle: DOMContentLoaded, load, beforeunload, unload - JavaScript.info](https://javascript.info/onload-ondomcontentloaded)

#### DNS Prefetching

`<link rel="dns-prefetch" href="//host_name_to_prefetch.com">`

* [DNS Prefetching - The Chromium Projects](https://www.chromium.org/developers/design-documents/dns-prefetching)
* [DNS Prefetching - 預先做DNS解析，幫助網頁載入速度更快](https://cythilya.blogspot.tw/2016/06/dns-prefetching.html)
* [DNS Prefetching的两三事](http://www.jianshu.com/p/c3a14a853c79)
* [X-DNS-Prefetch-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-DNS-Prefetch-Control)

#### Content Preloading

`<link rel="preload">`

https://developer.mozilla.org/en-US/docs/Web/HTML/Preloading_content

#### Link Prefetching

`<link rel="prefetch" href="/images/big.jpeg">`

https://developer.mozilla.org/en-US/docs/Web/HTTP/Link_prefetching_FAQ

#### Stream Rendering
* [Vue.js SSR - Streaming](https://ssr.vuejs.org/en/streaming.html)
* [aickin/react-dom-stream](https://github.com/aickin/react-dom-stream): 使用 Stream 取代 `ReactDOM.renderToString()`
* [Stream Your Way to Immediate Responses - Google](https://developers.google.com/web/updates/2016/06/sw-readablestreams): 涵蓋了一些 Stream 的基礎介紹。
* [Faster React SSR With Rapscallion](https://formidable.com/blog/2017/introducing-rapscallion/): 這邊有一些 react stream rendering 的介紹。

#### Further readings

* [Pre-* tricks](https://css-tricks.com/prefetching-preloading-prebrowsing/)
* [Best Practices for Speeding Up Your Web Site - YDN](https://developer.yahoo.com/performance/rules.html)

### User Xperience
* [如何修正壞 UI](https://medium.com/@zonble/%E7%BF%BB%E8%AD%AF-%E5%A6%82%E4%BD%95%E4%BF%AE%E6%AD%A3%E5%A3%9E-ui-2f972da15d5b)