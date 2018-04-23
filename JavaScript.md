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