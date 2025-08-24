# entryjs
- 어떻게 실행하는지 모르겠음
- 실패한 시도
    - `npm:@entrylabs/entry@4.0.20`
    - `https://esm.sh/@entrylabs/entry@4.0.20`
    - 깃헙 build 브랜치에서 `entry.min.js` 다운받기
    - `https://corsproxy.io/?url=https://playentry.org/lib/entry-js/dist/entry.min.js?v=250808-165147`
    - `https://corsproxy.io/?url=https://playentry.org/_next/static/chunks/main-006dbfa4bee868bd.js`

## 실패
```js
const EntryVideoLegacy = {}

await import("https://corsproxy.io/?url=https://entry-cdn.pstatic.net/lib/entry-tool/dist/entry-tool.js?v=250808-165147")
await import("https://corsproxy.io/?url=https://playentry.org/lib/entry-js/dist/entry.min.js?v=250808-165147")
```
```
Uncaught ReferenceError: EntryVideoLegacy is not defined
(entry.min.js)
```
