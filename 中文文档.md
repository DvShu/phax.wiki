`phax` 是一个基于浏览器 `fetch API` 的轻量级的 `HTTP` 客户端。
## 安装
### 使用 `npm` 或者 `yarn`
```javascript
npm install phax --save
// or
yarn add phax
```
### 使用 `CDN`
```javascript
<script src="https://cdn.jsdelivr.net/npm/phax@0.0.2/dist/index.min.js"></script>
```
### 下载
如果希望直接下载到本地进行使用，可以从发布的版本上，下载最新版，下载目录中的 `dist/index.js` 就是打包过后的 `UMD` 格式的文件。
> 注意：不推荐使用这种方式，如果是这种情况，推荐使用上面的使用 `CDN` 的方式。
## 使用
`phax` 暂时只支持 `get`、`post` 两种请求方法；并且默认设置 `credentials: "same-origin"`；
```javascript
import { get, post } from 'phax'; // ES6 module

window.phax.get
window.phax.post
// or
phax.get
phax.post

get()
  .json() // Method of processing the returned result
  .then(function(res) { // Response.ok == true
    console.log(res);
  })
  .catch(function(err) {
    if (err.name === 'StatusError') { // HTTP statuses error
      console.log(err.statusCode + ' & ' + err.message);
    } else { // Network error
      console.log(err);
    }
  })
```
`phax` 包含5种处理返回结果的方法，分别返回相应格式的数据 `Promise`：`text()`、`json()`、`arrayBuffer()`、`blob()`、`formData()`，详情请参阅：[fetch-body](https://developer.mozilla.org/zh-CN/docs/Web/API/Fetch_API/Using_Fetch#Body 'fetch-body')。  
对于 `error` 的处理上，`phax` 的 `error` 除了包含原始的 `fetch error`，还包含 `HTTP Status Error`，详细请参考：[HTTP Status Error](https://github.com/github/fetch#handling-http-error-statuses "Http Status Error")。  
对于函数的请求参数请参阅：[fetch-polyfill](https://github.com/github/fetch "fetch-polyfill") 或 [fetch](https://developer.mozilla.org/zh-CN/docs/Web/API/Fetch_API "fetch")。
> 备注：后续根据情况会支持更多的请求方法[`DELETE`, 'PUT'……]。
## 示例
### GET
执行 `GET` 请求。
```javascript
import { get } from 'phax';

get('/user?id=1')
  .json()
  .then(function(res) {
    console.log(res); // json
  })
  .catch(function(err) {
    console.log(err);
  });

// Want to use async/await? Add the `async` keyword to your outer function/method.
async function getUser() {
  try {
    const response = await get('/user?id=12345').json();
    console.log(response);
  } catch (error) {
    console.error(error);
  }
}
```
> 注意：`async/await`是ECMAScript 2017的一部分，在`Internet Explorer`和旧版浏览器中不受支持，因此请谨慎使用。
### POST
#### 发送 `json` 格式的数据
```javascript
post('/post_user', { json: { name: 'LIVI' } }).json()
```
#### 发送 `application/x-www-form-urlencoded` 格式参数
要发送 `application/x-www-form-urlencoded` 格式的参数，您可以使用以下方式中的任何一种：
 1. 使用 [URLSearchParams](https://developer.mozilla.org/zh-CN/docs/Web/API/URLSearchParams "URLSearchParams")：
    ```javascript
    var params = new URLSearchParams();
    params.append('param1', 'value1');
    params.append('param2', 'value2');
    post('/foo', { body: params })
    ```
    > 注意：并不是所有的浏览器都支持 `URLSearchParams`，请通过 [caniuse.com](https://caniuse.com/#feat=urlsearchparams "can i use URLSearchParams") 查询浏览器的兼容情况；如果您的环境不兼容 `URLSearchParams` 可以考虑使用 [polyfill](https://github.com/WebReflection/url-search-params "URLSearchParams polyfill")。
 2. 您可以使用 [qs](https://github.com/ljharb/qs "qs") 库来进行参数处理：
    ```javascript
    post('/foo', {
      headers: { 'content-type': 'application/x-www-form-urlencoded' },
      body: qs.stringify({ bar: 123 })
    })
    ```
 3. 如果参数比较少，您也可以手动组装参数：
    ```javascript
    var params = 'bar=123&name=LIVI&age=18'

    post('/foo', {
      headers: { 'content-type': 'application/x-www-form-urlencoded' },
      body: params
    })
    ```
    > 备注：后续可能会考虑作一个简单的支持。
## Promises
要使用 `phax` 需要用到原生的 `ES6 Promise`，请查询 [Promise 兼容性](https://caniuse.com/promises "promises-supported")。如果您的环境不支持 `Promise`，可以使用 [polyfill](https://github.com/stefanpenner/es6-promise "es6-promise")。  
推荐使用 `CDN` 的方式引入：
```javascript
<script src="https://cdn.jsdelivr.net/npm/es6-promise@4.2.5/dist/es6-promise.auto.min.js"></script>
```
## fetch
`phax` 依赖于原生的 `fetch API`，使用前请先查询 [fetch 的浏览器兼容性](https://caniuse.com/fetch "fetch-supported")。如果您的环境不支持 `fetch`，可以考虑使用 [polyfill](https://github.com/github/fetch "fetch-polyfill")。  
推荐使用 `CDN` 的方式引入：
```javascript
<script src="https://cdn.jsdelivr.net/npm/whatwg-fetch@3.0.0/dist/fetch.umd.min.js"></script>
```
## TypeScript
`phax` 包含了 [TypeScript](https://www.typescriptlang.org/ "TypeScript") 定义，您可以直接使用：
```javascript
import { get, post } from 'phax';

get('/test?id=1').json(); // get

post('/post').json();
```
