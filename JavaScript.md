## Fundamentals
* [JavaScript.info: The Modern JavaScript Tutorial](http://javascript.info/)
  * 這邊我打算翻譯他的 Repo，然後還有一些已經翻譯的放在 [Gist](https://gist.github.com/ajhsu/e04596492e3b94e2801498376aed0370)。

## Front-End Frameworks

## Best Practices
* [JS the right way](http://jstherightway.org/): 包含 Code Style, The Good Parts, Must See, Patterns

## Coding Style

### ESLint
* [淺入淺出 eslint 與實作](https://denny.qollie.com/2016/07/11/eslint-fxcking-setup/)

## Functional Programming & Immutable Data Structures
* [Anjana Vakil: Immutable data structures for functional JS | JSConf EU 2017](https://www.youtube.com/watch?v=Wo0qiGPSV-s)
* [James Long: Immutable Data Structures and JavaScript](http://jlongster.com/Using-Immutable-Data-Structures-in-JavaScript)

## Conference Videos
* [JSConf EU 2017](https://www.youtube.com/playlist?list=PL37ZVnwpeshFmAPr65sU2O5WMs7_CGjs_)

## Type System
* [Flow: A Static Type Checker for JavaScript](https://flow.org/en/)
  * 型別一律都是小寫，如：`x: number, y: string, z: boolean`，因為大寫是原生 JavaScript 類別的建構子。[來源](https://flow.org/en/docs/types/primitives/)
  * 試玩後的反思：像這樣的強型別系統加上去，其實也需要一些時間成本，效益不一定會大於投入時間；而對於原本 Unit Test 已經完善的 JavaScript 專案來說，強型別不一定是 Must Have，而是一個 Nice To Have 的工具。總覺得，真的遇到常常被型別或者資料結構衝康的時候，再來考慮導入。
  * 後來想想，因為 Flow 「可有可無」的特性，其實可以考慮只加在急需要型別檢查的部分即可，它的好處就是不用整個專案都走強型別（如 TypeScript）。

## Performance

### Back-End Performance
* Asset Compression
  * PNG Compression
    * TinyPNG
  * Text-file compression
    * UglifyJS
* Gzip Compression

### Front-End Performance
#### Actual
* Tree-shaking: 拔掉那些沒有執行到的程式碼。
  * [How to do proper tree-shaking in Webpack 2](https://blog.craftlab.hu/how-to-do-proper-tree-shaking-in-webpack-2-e27852af8b21)
* [CommonsChunkPlugin](https://webpack.js.org/plugins/commons-chunk-plugin/): By separating common modules from bundles, the resulting chunked file can be loaded once initially, and stored in cache for later use. 把 Bundle 裡面有共用到的模組獨立拔出來，這樣除了可以避免重複，也可以針對它做快取。
* Code-splitting
* Dynamic import
* Service Workers
* 只渲染會看到的部分 (Detecting visibility of elements)
  * Element.getBoundingClientRect
  * [Intersection Observer API (Experimental)](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
* Faster Connections
  * DNS pre-resolve: `<link rel="dns-prefetch" href="...">`
  * TCP pre-connect: `<link rel="preconnect" href="...">`
  * Resource pre-fetch: `<link rel="preload" href="..." as="script">`, `<link rel="prefetch" href="...">`
* Website structure
  * Minimal app shell: 最小化那個最主要的 shell bundle，然後透過 lazy load 來載入其他 fragment bundle。
* Benchmark
  * Chrome DevTools Profile
  * [react-addons-perf](https://facebook.github.io/react/docs/perf.html): 用來測量 React Component 渲染時間及元件數量。

#### Virtual
* [Perceived Performance](https://en.wikipedia.org/wiki/Perceived_performance): It appears faster to the user as well as providing a visual cue to let them know the system is handling their request. (只是讓使用者覺得載入很快的技巧。)
  * Skeleton Screen
    * [How to Speed Up Your UX with Skeleton Screens](https://www.sitepoint.com/how-to-speed-up-your-ux-with-skeleton-screens/)
    * [这个控件叫：Skeleton Screen/加载占位图](http://www.ftium4.com/skeleton-screen.html)
  * Intrinsic placeholder
* Progressive Enhancement
* Progressive Booting

### Testing

#### Headless Chrome
* [chrome-remote-interface](https://github.com/cyrus-and/chrome-remote-interface): Low-level protocol API that can control headless Chrome.
* [puppeteer](https://github.com/GoogleChrome/puppeteer): High-level use-case driven API that also can control headless Chrome.
  * 試玩了一下還蠻不錯的，API 很簡單使用，chrome-remote-interface 有的基本功能也都有（包含頁面操控、截圖、整頁截圖、網路流量監聽等）
* [What purpose does puppeteer serve over chrome-remote-interface? #289](https://github.com/GoogleChrome/puppeteer/issues/66)
* [graphcool/chromeless](https://github.com/graphcool/chromeless)

## Checklist
* [Front-End Performance Checklist 2017](https://www.smashingmagazine.com/2016/12/front-end-performance-checklist-2017-pdf-pages/)
* [Progressive Web App Checklist - Google](https://developers.google.com/web/progressive-web-apps/checklist)

## Articles
* [Is Vanilla JavaScript worth learning? Absolutely.](https://medium.freecodecamp.org/is-vanilla-javascript-worth-learning-absolutely-c2c67140ac34)