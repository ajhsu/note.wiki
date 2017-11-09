## Checklist

Here are some guides in more practical way:
* [Google Progressive Web App Checklist](https://developers.google.com/web/progressive-web-apps/checklist)
* [Front End Performance Checklist 2017](https://www.smashingmagazine.com/2016/12/front-end-performance-checklist-2017-pdf-pages/)
* [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist): The ultimate Front-End checklist

### Metadata
* Check page titles / descriptions
* Test Facebook sharing. Provide og-tags if needed
* Does Favicon load? Pin the tab in Safari to check pinned icon
* Repeat this section for all languages
* (Google Search Console) (Sitemap) (To-be-study)
* Charset is set
*  Viewport meta tag
* X-UA-Compatible meta tag

```
<meta http-equiv="X-UA-Compatible" content="IE=edge">
```

* Format detection meta tags

```
<meta name="format-detection" content="telephone=no"/>
<meta name="format-detection" content="address=no"/>
```

* Apple-specific meta tags
* Facebook OG meta tags
* Twitter cards meta tags

### Responsive Web Design
* Check responsive design for typical resolutions (320, 480, 1024, 1600, 2k)
* Print version
* Noscript version

### Assets
* Favicon 16x16, 32x32
* Apple icons

```
<link rel="apple-touch-icon" href="57x57.png">
<link rel="apple-touch-icon" href="72x72.png" sizes="72x72">
<link rel="apple-touch-icon" href="114x114.png" sizes="114x114">
<link rel="apple-touch-startup-image" href="57x57.png">
```

* Android icons

```
<link rel="icon" sizes="192x192" href="nice-highres.png">
<link rel="icon" sizes="128x128" href="niceicon.png">
```

* Support Retina displays
* Search sources for `http://`. Replace by `https://`
* Find out all of mixed contents (http within https page or vice versa)
* Lint (s)css sources
* Webfonts: is the live domain configured in services like Typekit, Fonts.com etc.?
* Is the browserlist properly configured for autoprefixer and babel-preset-env?
* CSS combined in one file
* CSS minified
* CSS is compressed
* No CSS inline
* Static files are compressed with gzip
* Static files are pre-compressed on the server
* HTML is compressed with gzip
* Usage of correct image image formats
* Usage of responsive images
* Images are optimized (ImageOptim…)
* Image are cached in the browser
* SVG files are minized
* SVG files are used where possible (?)
* Only fonts that are used are loaded
*  Browser cache is used efficiently
* ETags is not used
* Expires, cache-control and max-age headers for static * resources is set to 1 year
* Asychronous loading of non-critical content
* Tracking scripts loaded asynchronously
* Correct language set by the server
* Correct content types set by the server
* JS 代码是否尽量放在底部？CSS 代码是否尽量放在了顶部？
* 是否部署 CDN 或者开启了缓存功能？
* 上线或者发布前，是否对静态资源进行打包、压缩处理？
* 正确使用预加载、懒加载等技术手段提高性能。
* 是否对图片等资源进行压缩以及 CSS Sprite 处理？

### Scripts

* Is `yarn.lock` present?
* Check JS lint errors. Remove all console.log lines in scripts
* Check for console errors
* Build for production mode (`node_env=production`)
* JavaScript combined in one file (Not that neccessary)
* JavaScript minified
* JavaScript is compressed
* No JavaScript inline
* 是否有冗余代码没有注释掉或者删掉？例如：删除或者注释 console.log 避免低端 IE 报错等。

### Analytics
* Page view
* Event tracking
* (Tag Manager?)

### Security

* Forms: fill out with wrong/right values
* HTTPS is used on all pages
* There is no mixed content on the pages
* external plugins and trackings get loaded via HTTPS
* Cross-Site-Scripting is not possible
* HSTS Header is set
  * [Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security): The HTTP Strict-Transport-Security response header (often abbreviated as HSTS) is a security feature that lets a web site tell browsers that it should only be communicated with using HTTPS, instead of using HTTP.
* 所有的用户可以在页面中输入信息的地方，是否做了防 XSS 以及特殊字符的过滤处理？
* 与后端接口交互，获取信息使用 GET 方式，传送信息使用 POST 方式。后端接口应对各项参数做校验。前端也要判断接口是否返回合法、正确。
* 开发与 DOM 操作有关的代码时，是否对 DOM 不存在或者被人为修改的情况做处理？
* 获取数据和信息时，是否对类型做过处理和转换并设置为空时的默认值？比如：var num = parseInt(Str);
* 在所有会发生错误的地方，是否编写了错误处理逻辑？比如：阻止继续执行、显示错误信息、记录错误日志和信息等。
* 代码里获取 window.location 相关属性的地方，是否对里面的 XSS 字符做了过滤处理？

### Performance
* Provide Skeleton Screen state
* Evaluate total weight of at least homepage
* Open Inspector network/timeline tab to identify heavy assets
* Check if heavy assets are cached
* Use the Chrome DevTools and throttle your CPU and network with 10x CPU slowdown and set the network to "Good 3G".
* Should provide each states since initial loading (initial => loading => complete / error)
* HTTP/2 is being used
* CDN is used for static files
* CDN is used for content pages
* Cookie-Less Domain is used for static files (?)
* DNS prefetching is used
  * `<link rel="preload" as="script">` (CSS, JS and fonts)
  * `<link rel="dns-prefetch">` (for Domain, which provides static resources, eg.: Images, and Tracking Tools)
* Image sizes are specified on the website
* CSS is loaded in the header
* Scripts are loaded in the footer
* Scripts are loaded with `defer`-attribute
* Scripts are loaded in the header after styles are loaded
* Scrolling is possible with 60fps
* Response initial page within 100ms.
* No usage of document.write
* CPU usage
* Memory usage
* GPU usage
* [Google PageSpeed tools](https://developers.google.com/speed/pagespeed/)
* Evaluate runtime performance with RAIL model
  * [RAIL Model](https://developers.google.com/web/fundamentals/performance/rail): RAIL stands for response, animation, idle and load.
  * [Simplified Table](https://www.smashingmagazine.com/2015/10/rail-user-centric-model-performance/)

## Cross-Browser
* Website is loading on all current desktop browsers (Safari, Firefox, Chrome, IE11, EDGE)
* Website is loading on all current mobile browser (Chrome for Android, iOS Safari)
* Viewport Meta Tag is used correctly
* Usage of correct input types

### Translation
* Are all strings / images present (and translated)?
* Correct language set in HTML tag

### Error Handling
* Are 404, 500 and 503 pages provided? Do they provide useful content like 'back to home', search or a navigation tree?
* Check all pages for n+1 problems
* Try subscribing to a newsletter with incorrect & correct email (use correct mail twice to get 'already subscribed' message)

### SEO
* Pages can be indexed
* Mobile version of website is available
* HTTPS is used on all pages
* Sitemap is available
* Structured-Data is used where possible
* Headlines used
* Headlines in correct order
* Meta descriptions used
* Meta keywords used
* Meta title is filled correctly
* Keywords used in headlines
* Images use the alt-attribute
* Links use a title-attribute
* Links in navigation do not use title-attribute
* No Duplicate Content
* Usage of absolute URLs
* Internal links point to HTTPS version of page
* Redirects are done with 301
* No 404-errors
* No 500-errors
* Canonical Tags are used if applicable
* Ratio Code:Content is around 25% for shop pages and 50% * for content pages
* Validate HTML ([W3C Markup Validator] (https://validator.w3.org/))
* Validate CSS ([W3C CSS Validator] (http://jigsaw.w3.org/css-validator/))

### Testing
* 是否有资源加载出错或者失败？
* 是否按照项目要求，使用相关设备以及浏览器进行测试和体验？
* 是否对边界条件以及看起来比较极端的情况做过测试？
* [W3C Link Checker](https://validator.w3.org/checklink)

### Accessibility
* Color Contrast is good (WCAG 2.0)
* WAI-ARIA roles are used
* Usage of accessible elements like nav, footer, aside
* URLs are accessible
* Keyboard accessibility is available
* Correct input types are used

### Availability
* `robots.txt` for health check
* Is the url being monitored by our uptime-monitor?
* Is the server being monitored by our server-monitor?
* 是否考虑过如果发生线上故障，如何做回滚处理？处理什么文件？
* 功能与功能之间是否足够独立？是否设置开关？当某个功能发生故障是否可以通过开关关掉？

### Uncatogorized
* Strict usage of domain with or without www (?)

## Checklist References
* [Google Progressive Web App Checklist](https://developers.google.com/web/progressive-web-apps/checklist)
* [Front End Performance Checklist 2017](https://www.smashingmagazine.com/2016/12/front-end-performance-checklist-2017-pdf-pages/)
* [albburtsev/frontend-developer-checklist](https://github.com/albburtsev/frontend-developer-checklist)
* [drublic/checklist](https://github.com/drublic/checklist)
* [smohadjer/frontend-checklist](https://github.com/smohadjer/frontend-checklist)
* [yujiangshui/front-end-code-checklist](https://github.com/yujiangshui/front-end-code-checklist)
* [spatie/checklist-going-live](https://github.com/spatie/checklist-going-live)
* [A Checklist for Website Reviews from drublic](https://drublic.de/blog/frontend-checklist/)